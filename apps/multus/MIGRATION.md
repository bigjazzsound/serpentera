# Migrating multus to the bjw-s-labs Helm chart (1.3.7)

This replaces the raw upstream `multus-daemonset-thick.yml` (applied from a
GitHub URL via kustomize, with a memory patch on top) with the bjw-s-labs
`multus` Helm chart, version `1.3.7`.

Chart: <https://github.com/bjw-s-labs/helm-charts/releases/tag/multus-1.3.7>
(appVersion `4.2.4`, common library `5.4.0` — the same common library the
rest of this repo already uses through `app-template`).

1.3.6 → 1.3.7 only bumps the common library 5.3.0 → 5.4.0; the chart's own
`templates/common.yaml` is unchanged between the two tags.

---

## What actually changes

| | Before (upstream thick) | After (chart 1.3.7) |
|---|---|---|
| Deployment | `multus-daemonset-thick.yml` applied by kustomize | HelmRelease, chart `multus` |
| Mode | thick (client/server over a unix socket) | thin (`/thin_entrypoint`) |
| Image | `multus-cni:snapshot-thick` | `multus-cni:v4.2.4` |
| DaemonSet | `kube-multus-ds` | `multus` |
| Selector | `name: multus` | `app.kubernetes.io/*` |
| Init container | `install-multus-binary` | `cni-plugins:1.9.1` rsync |
| `hostPID` | `true` | `false` |
| Privileged | `true` | `false` (`NET_ADMIN` only) |
| Pod RBAC | pods `get,list,update,watch` | pods `get,update` |
| Memory limit | 256Mi (patched in `kustomization.yml`) | 256Mi |

The memory limit is not a change: `apps/multus/kustomization.yml` on `main`
already patches the upstream DaemonSet to 256Mi, and the cluster is running
that. The chart sets the same value, so nothing regresses.

Three of these differences matter enough to call out.

### 1. Thick → thin is a different deployment model, not a repackaging

In thick mode the `multus-daemon` runs in the pod and serves a unix socket;
the CNI runtime invokes the `multus-shim` binary on the host, which proxies to
the daemon over that socket. In thin mode the `multus` binary on the host is
the CNI plugin and does the work itself, talking to the API server using a
kubeconfig that `/thin_entrypoint` writes to
`/etc/cni/net.d/multus.d/multus.kubeconfig`.

The naming is a trap: the binary thick installs is called `multus-shim`,
which reads like "thin plugin" but means the opposite.

Both modes write `/etc/cni/net.d/00-multus.conf`, and the two write
*different* files (thick writes `"type":"multus-shim"`, thin writes
`"type":"multus"` with the delegates inlined). The old DaemonSet must therefore
be gone before the new one starts, or the two will overwrite each other's
config.

### 2. The chart's RBAC is narrower

The chart grants `get,update` on pods; upstream thick grants
`get,list,update,watch`. The `list,watch` verbs are what the thick daemon's
pod informer needs. Thin mode has no informer and does a direct `GetPod`, so
`get` is sufficient. This is also why the 50Mi memory problem disappears: the
informer that was caching every pod in the cluster was the thing that was
thrashing its cgroup and starving the client-go rate limiter.

### 3. The DaemonSet name changes

The chart derives the DaemonSet name from the release name, so it renders as
`multus`, not `kube-multus-ds`. There is no `forceRename` and no
`global.nameOverride` — the name is whatever `bjw-s.common.lib.chart.names.fullname`
produces from the release name.

Because the names differ, the new DaemonSet is a *different object*. The old
one cannot be adopted or updated in place, and the immutable-`spec.selector`
failure that a same-name migration would hit does not arise. That is a
convenience, not a licence to skip the delete: two CNI plugins must never
coexist on a node.

---

## Cutover procedure

The old DaemonSet has to be deleted by hand.

`helm-controller` v1.7.3 (the version running here) vendors Helm v4 and sets
`install.TakeOwnership = !install.disableTakeOwnership`, which is **true** by
default. So Helm will adopt an existing object rather than failing with
`invalid ownership metadata` — it gains the `app.kubernetes.io/managed-by: Helm`
label and the `meta.helm.sh/*` annotations.

Three of the five old objects collide by name with what the chart creates, so
Helm would adopt them rather than create them:

| Object | Old name | New name | Collides |
|---|---|---|---|
| DaemonSet | `kube-multus-ds` | `multus` | no |
| ServiceAccount | `multus` | `multus` | **yes** |
| ClusterRole | `multus` | `multus` | **yes** |
| ClusterRoleBinding | `multus` | `multus` | **yes** |
| ConfigMap | `multus-daemon-config` | — | no |

Deleting all five up front means Helm creates everything fresh and nothing is
adopted, which is easier to reason about.

This is **mandatory, not a convenience**. `clusters/prod/multus.yml` runs with
`prune: false` for the duration of the cutover (see "Why pruning is off" below),
so Flux will not remove a straggler for you — and once the reconcile advances
`status.inventory`, it never will, because the object is no longer tracked. A
surviving thick DaemonSet fights the new one over `00-multus.conf` on every
node, which is a silent, cluster-wide CNI failure with no error anywhere. Delete
all five, and confirm each delete succeeded.

### Why pruning is off

The `NetworkAttachmentDefinition` CRD is no longer applied from this repo —
there is no `apps/multus/crd.yml`. The chart owns it via
`install.crds: CreateReplace` and `upgrade.crds: CreateReplace`.

The CRD is currently in the `multus` Kustomization's inventory, applied from the
upstream thick manifest's URL. Dropping it from the desired set while `prune:
true` would make Flux delete it, and deleting the CRD deletes every
`NetworkAttachmentDefinition` in the cluster — including the three macvlan NADs
that `hass`, `mqtt`, `music-assistant` and `omada-controller` depend on. Helm
recreating the CRD afterwards would not bring the NADs back.

So `clusters/prod/multus.yml` sets `prune: false` for the cutover. One
reconcile with pruning off is enough, because kustomize-controller overwrites
`status.inventory` with the new object set *before* it prunes
(`obj.Status.Inventory = newInventory`, then `inventory.Diff(old, new)`, then
`prune()`, which returns early when `spec.Prune` is false). The CRD stops being
tracked, and restoring `prune: true` later has nothing to diff it against.

That is a one-way door, which is why Step 7 below checks the inventory before
pruning is turned back on.

### Step 0 — suspend the `multus` Kustomization

The `multus` Kustomization is **not** suspended by default. It runs with
`interval: 5m0s`, `wait: true`, sourced from the `flux-system` GitRepository.
Suspending is what makes this a controlled operation rather than a race.

```bash
flux suspend kustomization multus
```

Order matters. Suspend **before** the cluster is pointed at a branch that
contains this change, not after — otherwise Flux reconciles the new
`apps/multus` the moment the source switches, and the cutover starts without
the delete step.

The `spec.suspend` field is not set in `clusters/prod/multus.yml`, so it is
owned by the `flux` CLI's field manager rather than kustomize-controller's.
Server-side apply of a manifest that omits the field should leave it alone,
but verify rather than assume:

```bash
kubectl get kustomization multus -n flux-system -o jsonpath='{.spec.suspend}{"\n"}'
```

It must print `true` after the first reconcile against the new source.

### Step 1 — verify the preconditions

```bash
kubectl get nodes                       # all Ready
kubectl get pods -n kube-system -l app=multus   # old DaemonSet running
kubectl get network-attachment-definitions.k8s.cni.cncf.io -A
```

### Step 2 — delete the old multus objects

This stops the old daemon. Pods already running keep their network; new pods
cannot get a network until the new DaemonSet is up, so do this in a window
where that is acceptable.

```bash
kubectl delete ds kube-multus-ds -n kube-system
kubectl delete sa multus -n kube-system
kubectl delete clusterrole multus
kubectl delete clusterrolebinding multus
kubectl delete cm multus-daemon-config -n kube-system
```

Leave the CRD alone. It is in the Kustomization's old inventory, so if you
delete it by hand here nothing recreates it until helm-controller reaches the
chart's `crds/` directory — and deleting it takes every
`NetworkAttachmentDefinition` in the cluster with it, including the three macvlan
NADs that `hass`, `mqtt`, `music-assistant` and `omada-controller` depend on.
The HelmRelease takes ownership of it during Step 3.

### Step 3 — apply the new HelmRelease

With the change pushed and the old objects deleted:

```bash
flux reconcile source git flux-system
flux resume kustomization multus
```

`flux reconcile kustomization multus` will not work while it is suspended —
`flux resume` is what clears `spec.suspend`. Resuming applies the
HelmRepository and HelmRelease; helm-controller then installs the chart
against the already-deleted old objects, so nothing is adopted.

Then confirm the release came up:

```bash
kubectl get helmrelease multus -n flux-system
kubectl rollout status ds/multus -n kube-system
```

If the HelmRelease reports an error, check the release directly:

```bash
kubectl get secret -n flux-system -l owner=helm,name=multus -o name
helm -n kube-system get release multus   # if the helm CLI is available
```

Common causes:

- `invalid ownership metadata` — an object was left behind that Helm did not
  adopt. Check for leftovers:

```bash
kubectl get ds/kube-multus-ds -n kube-system
kubectl get sa/multus -n kube-system
kubectl get clusterrole/multus clusterrolebinding/multus
```

### Step 4 — verify CNI on every node

```bash
kubectl get pods -n kube-system -o wide | grep multus
kubectl get ds multus -n kube-system -o jsonpath='{.status.numberReady}/{.status.desiredNumberScheduled}{"\n"}'
```

Check that each node has the new config and the binary:

```bash
kubectl logs -n kube-system ds/multus | tail
```

The thin entrypoint logs `kubeconfig is created in
/host/etc/cni/net.d/multus.d/multus.kubeconfig`, `multus config file is
created.` and `Entering watch loop...`.

**You cannot `kubectl exec` into the multus container to read the host paths.**
The image is distroless — `cat`, `ls` and `sh` are all absent, so
`kubectl exec -n kube-system ds/multus -- cat /host/etc/cni/net.d/00-multus.conf`
fails with `exec: "cat": executable file not found in $PATH`. The same applies
to `ls /host/opt/cni/bin`. To read those paths, either SSH to the node or run a
throwaway pod with a `hostPath` mount on `/etc/cni/net.d` and `/opt/cni/bin`.

### Step 5 — verify the NetworkAttachmentDefinitions still work

Existing pods keep the interfaces they already have, so checking them only
proves nothing regressed. The real test is a **new** pod, because it exercises
the new CNI path end to end:

```bash
kubectl run multus-cni-test --image=busybox:1.37 --restart=Never \
  --annotations="k8s.v1.cni.cncf.io/networks=kube-system/multus-lan" \
  --command -- sleep 300
kubectl wait pod/multus-cni-test --for=condition=Ready --timeout=90s
kubectl exec multus-cni-test -- ip addr show
kubectl delete pod multus-cni-test
```

The annotation must namespace-qualify the NAD. A bare `multus-lan` resolves in
the *pod's* namespace, and since the NADs live in `kube-system` that fails with
`cannot find a network-attachment-definition (multus-lan) in namespace
(default)` — which looks like a broken CNI but is not.

`ip addr show` should list `eth0` with a `10.244.x.x` cluster address and
`net1` with a `10.0.0.x` address from the macvlan delegate.

Note that `ip -br addr` is not portable across the app images — `hass-0` runs
BusyBox's `ip`, which has no `-br`, and `mass-0` and `omada-controller-0` have
no `ip` at all.

### Step 6 — check the memory behaviour

```bash
kubectl top pod -n kube-system | grep multus
```

The pods run at 2–3Mi against the 256Mi limit. Thin mode has no pod informer,
so the failure mode that put the old daemon at 99.98% of 50Mi with 688,614
limit hits is gone regardless of the limit.

Do not use `-l app.kubernetes.io/name=multus` as a selector. `fullnameOverride`
pins the *resource* names to `multus`, but the `app.kubernetes.io/name` label
comes from `nameOverride`, which still defaults to the release name
`kube-system-multus`. Use `app.kubernetes.io/controller=multus`, or just grep.

### Step 7 — turn pruning back on

Only after Steps 3–6 have all passed. This is the point of no return for the
CRD handoff, so check the inventory first:

```bash
kubectl get kustomization multus -n flux-system \
  -o jsonpath='{range .status.inventory.entries[*]}{.id}{"\n"}{end}'
```

The CRD must **not** appear in that list. The expected contents are the
HelmRepository, the HelmRelease and the generated ConfigMap:

```
_multus_source.toolkit.fluxcd.io_HelmRepository
flux-system_multus_helm.toolkit.fluxcd.io_HelmRelease
flux-system_multus-config-values-<hash>__ConfigMap
```

If the CRD is still listed, the reconcile with `prune: false` did not get far
enough to advance the inventory. Do not flip the flag — reconcile again and
re-check, or the CRD will be deleted and every NAD with it.

Also confirm helm-controller has taken the CRD:

```bash
kubectl get crd network-attachment-definitions.k8s.cni.cncf.io \
  -o jsonpath='{range .metadata.managedFields[*]}manager={.manager} operation={.operation}{"\n"}{end}'
```

`manager=helm-controller operation=Apply` must be present.

**Do not check for `meta.helm.sh/release-name` annotations.** Helm deliberately
does not treat `crds/` content as release resources, so it applies the CRD
without adding `meta.helm.sh/*` annotations or `app.kubernetes.io/managed-by`.
Those annotations are empty even after a successful handoff, and reading that
as "helm-controller has not taken the CRD" is a false negative. `managedFields`
is the reliable signal.

The CRD keeps both sets of labels — `kustomize.toolkit.fluxcd.io/*` from
before the handoff and `helm.toolkit.fluxcd.io/*` from after. Harmless, because
prune is inventory-driven rather than label-driven, but do not strip them and
do not let anything re-add the CRD to a Flux inventory.

Once both checks pass, set `prune: false` back to `prune: true` in
`clusters/prod/multus.yml`, commit and push. Flux reconciles, diffs an
inventory that no longer contains the CRD against a desired set that never
did, and prunes nothing.

After this, the CRD is Helm's: `install.crds: CreateReplace` and
`upgrade.crds: CreateReplace` keep it current on every chart bump.

---

## Rollback

The change is reversible by reverting the commit and re-applying the upstream
manifest:

```bash
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/refs/tags/v4.2.3/deployments/multus-daemonset-thick.yml
```

Note that the thick daemon and the thin plugin write different
`00-multus.conf` files. If you roll back, delete the chart's DaemonSet
(`multus`) before applying the thick one, otherwise the thin `/thin_entrypoint`
will overwrite the thick daemon's config on its next restart.

Rolling back also puts the CRD back under Flux: the upstream thick manifest
includes it, so re-applying it returns the CRD to the Kustomization's
inventory. That is fine, but it means the `prune: false` / `CreateReplace`
pairing no longer describes reality — if you roll back, revert
`clusters/prod/multus.yml` and `apps/multus/release.yml` in the same commit so
the two never disagree.

---

## Notes and known limitations

- **`cni-plugins` init container overwrites the host's CNI plugins.** The
  chart's init container rsyncs `/plugins/*` from
  `ghcr.io/home-operations/cni-plugins:1.9.1` into `/opt/cni/bin`. The node
  already has 19 plugins there, installed by k0s, and the rsync replaces
  same-named files (`bridge`, `host-local`, `macvlan`, `portmap`, ...). The
  plugin set is the same, so this should be a no-op in practice, but it does
  mean the binaries on the node change. Worth watching the first rollout.

- **The chart passes `--cleanup-config-on-exit`.** Upstream's thin deployment
  does not. When the multus container exits, the entrypoint removes
  `/etc/cni/net.d/00-multus.conf` from the host. During a node reboot or a
  DaemonSet rollout there is therefore a window in which the node has no
  multus config and pod creation on that node fails with a CNI error.
  Existing pods keep their networks; only new pods are affected. The
  upstream thick deployment does not behave this way — it leaves the config
  in place.

  The chart does not expose the container args, so this cannot be changed
  without a post-renderer patch on the container's `args` list. If the
  restart window proves too disruptive on a node that reboots often, that is
  the knob to reach for.

- **Tolerations are chart-hardcoded and cannot be set from values.** The chart
  merges its `hardcodedValues` block over the user values with
  `mergeOverwrite .Values (...)`, so `controllers.multus.pod.tolerations` is
  silently discarded and the rendered DaemonSet always gets exactly
  `[{key: CriticalAddonsOnly, operator: Exists}]`. The same applies to
  `hostNetwork`, `hostPID`, `priorityClassName` and
  `automountServiceAccountToken` — every key under `controllers.multus.pod`
  in the chart's `hardcodedValues` wins. There is no `controllers` block in
  `values-config.yml` for that reason.

  That single toleration is enough today: all three nodes are untainted
  (`kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints`
  shows `<none>` for each). If a node is ever tainted, multus will stop
  scheduling there and CNI on that node will break silently. Overriding it
  requires a `postRenderers` kustomize patch in `release.yml` targeting the
  DaemonSet by name — `multus`.

- **The DaemonSet name is pinned by `global.fullnameOverride`.** The bjw-s
  common library derives resource names from the release name, and
  helm-controller names the release `<targetNamespace>-<name>` — so with
  `targetNamespace: kube-system` the release is `kube-system-multus` and
  everything would render as `kube-system-multus`. `global.fullnameOverride:
  multus` pins it. Without it, `global.nameOverride` defaults to the release
  name and the fullname logic falls back to it, because it contains the chart
  name. Setting `global.nameOverride` to `kube-multus-ds` does *not* restore
  the old name — it renders `multus-kube-multus-ds`.

  Note that `fullnameOverride` pins resource *names* only. The
  `app.kubernetes.io/name` and `app.kubernetes.io/instance` **labels** come
  from `nameOverride`, so they are still `kube-system-multus`. Anything
  selecting on those labels must use that value, or select on
  `app.kubernetes.io/controller=multus` instead.

- **`serviceAccount.multus` must be supplied.** The chart's `hardcodedValues`
  declares `rbac.bindings.multus.subjects` with identifier `multus` but
  declares no matching `serviceAccount`, so the RBAC renderer fails with:

  ```
  execution error at (multus/templates/common.yaml:102:3): No enabled
  ServiceAccount found with this identifier. (rolebinding: 'multus',
  identifier: 'multus')
  ```

  This only reproduces when the release name is not `multus`, which is exactly
  what helm-controller does. **An offline `helm template multus ...` renders
  cleanly and hides the bug** — it only appears at install time, after the old
  thick DaemonSet has already been deleted. Always verify with the real release
  name: `helm template kube-system-multus <chart> -n kube-system -f
  apps/multus/values-config.yml`.

- **`storageNamespace: flux-system` is set explicitly.** The release secret is
  stored in the namespace of the HelmRelease, which is `flux-system`. The
  `targetNamespace` is `kube-system`, where the chart's resources land.

- **`install.createNamespace: false`.** `kube-system` always exists, and
  asking Helm to create it would be wrong.

- **`interval: 1m0s`** matches the convention used by every other app in this
  repo (only `immich` and `silo` use `30m0s`).

- **`install.crds: CreateReplace` and `upgrade.crds: CreateReplace`.** The
  chart ships the `NetworkAttachmentDefinition` CRD in its `crds/` directory
  and owns it; there is no `apps/multus/crd.yml`. `CreateReplace` means "new
  CRDs are created, existing CRDs are updated (replaced) but not deleted", so
  Helm can never remove the CRD or the NADs underneath it.

  Both fields are needed. `install.crds` defaults to `Create`, which leaves an
  existing CRD untouched, and `upgrade.crds` defaults to `Skip`, which means
  no upgrade ever touches it. Setting only `install.crds` would freeze the CRD
  at whatever it was at install time.

  The chart's copy is byte-for-byte identical to the file this repo used to
  apply, which in turn matches what upstream v4.2.3 ships — so the handoff
  changes nothing about the CRD itself, only about who applies it.

  The reason this needed the `prune: false` dance is that the CRD was in the
  `multus` Kustomization's inventory. Once Step 7 completes it is not, and
  from then on Flux has nothing to prune. See "Why pruning is off" above.

