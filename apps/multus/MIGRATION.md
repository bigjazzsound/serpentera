# Migrating multus to the bjw-s-labs Helm chart (1.3.7)

This replaces the raw upstream `multus-daemonset-thick.yml` (applied from a
GitHub URL via kustomize) with the bjw-s-labs `multus` Helm chart, version
`1.3.7`.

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
| DaemonSet | `kube-multus-ds` | `kube-multus-ds` (via `forceRename`) |
| Selector | `name: multus` | `app.kubernetes.io/*` |
| Init container | `install_multus -t thick` | `cni-plugins:1.9.1` rsync |
| `hostPID` | `true` | `false` |
| Privileged | `true` | `false` (`NET_ADMIN` only) |
| Pod RBAC | pods `get,list,update,watch` | pods `get,update` |
| Memory limit | 50Mi | 256Mi |

Three of these differences matter enough to call out.

### 1. Thick → thin is a different deployment model, not a repackaging

In thick mode the `multus-daemon` runs in the pod and serves a unix socket;
the CNI runtime invokes the `multus-shim` binary on the host, which proxies to
the daemon over that socket. In thin mode the `multus` binary on the host is
the CNI plugin and does the work itself, talking to the API server using a
kubeconfig that `/thin_entrypoint` writes to
`/etc/cni/net.d/multus.d/multus.kubeconfig`.

Both modes write `/etc/cni/net.d/00-multus.conf`, and the two write
*different* files (thick writes `"type":"multus-shim"`, thin writes
`"type":"multus"` with the delegates inlined). The old DaemonSet must therefore
be gone before the new one starts, or the two will overwrite each other's
config.

### 2. The DaemonSet selector is immutable

`spec.selector` cannot be changed on an existing DaemonSet. The new selector
(`app.kubernetes.io/*`) differs from the old one (`name: multus`), so this is a
delete-and-recreate, not an in-place upgrade. Helm cannot do that on its own.

### 3. The chart's RBAC is narrower

The chart grants `get,update` on pods; upstream thick grants
`get,list,update,watch`. The `list,watch` verbs are what the thick daemon's
pod informer needs. Thin mode has no informer and does a direct `GetPod`, so
`get` is sufficient. This is also why the 50Mi memory problem disappears: the
informer that was caching every pod in the cluster was the thing that was
thrashing its cgroup and starving the client-go rate limiter.

---

## Cutover procedure

The old DaemonSet has to be deleted by hand.

`helm-controller` v1.6.5 (the version running here) vendors Helm v4 and sets
`install.TakeOwnership = !install.disableTakeOwnership`, which is **true** by
default. So Helm will happily adopt the four existing objects rather than
failing with `invalid ownership metadata` — they gain the
`app.kubernetes.io/managed-by: Helm` label and the `meta.helm.sh/*`
annotations.

Adoption is not enough, though, because a DaemonSet's `spec.selector` is
immutable and the chart's selector differs from the current one:

```
$ kubectl apply ...   # new selector on the existing DS
The DaemonSet "kube-multus-ds" is invalid: spec.selector: Invalid value:
{"matchLabels":{"app.kubernetes.io/controller":"multus","app.kubernetes.io/instance":"multus","app.kubernetes.io/name":"multus","name":"multus"}}:
field is immutable
```

Helm's adoption path performs an update rather than a create, so the install
fails on that field. Leaving `disableTakeOwnership` unset is still correct —
setting it would only change the failure from "field is immutable" to
"invalid ownership metadata".

Deleting all four objects up front also avoids a race with Flux's prune. The
`multus` Kustomization has `prune: true` and the old inventory contains the
DaemonSet, ServiceAccount, ClusterRole and ClusterRoleBinding. If Helm
installed first it would adopt them, and Flux's prune would then delete them
out from under the release. Flux's prune only deletes objects carrying its own
`kustomize.toolkit.fluxcd.io/*` labels, so a Helm-created object is left
alone — but a Helm-*adopted* object still has them, and would be pruned.

Deleting first means Flux's prune is a no-op (not-found is ignored) and Helm
creates everything fresh.

### Step 0 — suspend the `multus` Kustomization

The `multus` Kustomization is **not** suspended by default. It runs with
`interval: 5m0s`, `prune: true`, `wait: true`, sourced from the
`flux-system` GitRepository on `main`. Deleting the old objects while it is
live means Flux reconciles within five minutes and re-applies the upstream
thick manifest still on `main`, recreating `kube-multus-ds` — which then
collides with the Helm install on the immutable selector. Suspending is what
makes this a controlled operation rather than a race.

```bash
flux suspend kustomization multus
```

The migration manifests must also be merged to `main` and pushed before the
Kustomization is resumed: the GitRepository tracks `main`, so a
branch-only change is invisible to the cluster.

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

Leave the CRD alone. This repo keeps applying it explicitly from
`apps/multus/crd.yml`, and the HelmRelease sets `install.crds: Skip` so that
helm-controller does not also try to create the chart's copy. That matters:
if the CRD were dropped from the manifest, Flux's prune would delete it, and
deleting the CRD deletes every `NetworkAttachmentDefinition` in the cluster —
including the three macvlan NADs that `hass`, `mqtt`, `music-assistant` and
`omada-controller` depend on.

### Step 3 — apply the new HelmRelease

With the change merged to `main` and pushed, and the old objects deleted:

```bash
flux reconcile source git flux-system
flux resume kustomization multus
```

`flux reconcile kustomization multus` will not work while it is suspended —
`flux resume` is what clears `spec.suspend`. Resuming applies the
HelmRepository and HelmRelease; helm-controller then installs the chart
against the already-deleted old objects, so nothing is adopted and the
immutable-selector problem does not arise.

Then confirm the release came up:

```bash
kubectl get helmrelease multus -n flux-system
kubectl rollout status ds/kube-multus-ds -n kube-system
```

If the HelmRelease reports an error, check the release directly:

```bash
kubectl get secret -n flux-system -l owner=helm,name=multus -o name
helm -n kube-system get release multus   # if the helm CLI is available
```

Common causes:

- `spec.selector: field is immutable` — the old DaemonSet was not deleted
  before the release was installed.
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
kubectl get ds kube-multus-ds -n kube-system -o jsonpath='{.status.numberReady}/{.status.desiredNumberScheduled}{"\n"}'
```

Check that each node has the new config and the binary:

```bash
kubectl exec -n kube-system ds/kube-multus-ds -- cat /host/etc/cni/net.d/00-multus.conf
kubectl exec -n kube-system ds/kube-multus-ds -- ls /host/opt/cni/bin
```

`00-multus.conf` should now be the thin variant — `"type":"multus"` with the
`10-kuberouter.conflist` delegates inlined — and `/host/opt/cni/bin` should
contain `multus` rather than `multus-shim`.

### Step 5 — verify the NetworkAttachmentDefinitions still work

The five pods that use the macvlan NADs are the real test, because they need
the delegate to run against a host interface (`eno1.400`, `eno1.500`) that
lives in the host network namespace:

```bash
kubectl get pods -n hass -o wide
kubectl get pods -n music-assistant -o wide
kubectl get pods -n omada-controller -o wide
```

Check a pod actually got the extra interfaces:

```bash
kubectl exec -n hass hass-0 -- ip -br addr
```

`hass-0` should show the `net1`/`net2`/`net3` interfaces for
`multus-lan`/`multus-dmz`/`multus-iot`.

### Step 6 — check the memory behaviour

```bash
kubectl top pod -n kube-system -l app.kubernetes.io/name=multus
kubectl exec -n kube-system ds/kube-multus-ds -- cat /sys/fs/cgroup/memory.stat | grep memory.events
```

`memory.events` should show no `high`/`max` hits. The old deployment was
sitting at 99.98% of 50Mi with 688,614 limit hits.

---

## Rollback

The change is reversible by reverting the commit and re-applying the upstream
manifest:

```bash
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/refs/tags/v4.2.3/deployments/multus-daemonset-thick.yml
```

Note that the thick daemon and the thin plugin write different
`00-multus.conf` files. If you roll back, delete the chart's DaemonSet
before applying the thick one, otherwise the thin `/thin_entrypoint` will
overwrite the thick daemon's config on its next restart.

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

- **The `tolerations` in `values-config.yml` are inert.** The chart merges its
  `hardcodedValues` block over the user values with
  `mergeOverwrite .Values (...)`, so the chart's hardcoded
  `tolerations: [{key: CriticalAddonsOnly}]` wins and the value in
  `values-config.yml` is silently discarded. The tolerations are restored by
  a `postRenderers` kustomize patch in `release.yml` instead. The value is
  left in `values-config.yml` only to document the intent — do not rely on it.

- **`global.nameOverride` is left at the chart default.** The chart hardcodes
  `global.nameOverride: "{{ .Release.Name }}"` when it is unset. Setting it
  explicitly to `multus` would be the same value, but `forceRename:
  kube-multus-ds` on the controller is what actually determines the rendered
  DaemonSet name — `global.nameOverride` would otherwise make it
  `multus-multus`. Setting `global.nameOverride` to `kube-multus-ds` does
  *not* work either: it renders the DaemonSet as `multus-kube-multus-ds`.
  Only `forceRename` gives the clean `kube-multus-ds`.

- **`storageNamespace: flux-system` is set explicitly.** The release secret is
  stored in the namespace of the HelmRelease, which is `flux-system`. The
  `targetNamespace` is `kube-system`, where the chart's resources land.

- **`install.createNamespace: false`.** `kube-system` always exists, and
  asking Helm to create it would be wrong.

- **`interval: 1m0s`** matches the convention used by every other app in this
  repo (only `immich` and `silo` use `30m0s`).

- **`install.crds: Skip`.** The chart ships the
  `NetworkAttachmentDefinition` CRD in its `crds/` directory. The CRD is
  already managed by Flux from `apps/multus/crd.yml`, and letting
  helm-controller create the chart's copy would put two controllers in
  conflict over the same object. `Skip` leaves the CRD entirely to Flux.
  Note that the chart's CRD is byte-for-byte equivalent to the one upstream
  v4.2.3 ships, so nothing is lost.

  Keeping the CRD in Flux also matters for a second reason: it is in the old
  inventory of the `multus` Kustomization. If it were dropped from the
  manifest, Flux's prune would delete it — and deleting the CRD deletes every
  `NetworkAttachmentDefinition` in the cluster, including the three macvlan
  NADs that `hass`, `mqtt`, `music-assistant` and `omada-controller` depend
  on.
