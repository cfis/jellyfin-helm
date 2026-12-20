# Jellyfin Helm Chart

## Contents

- [Introduction](#introduction)
- [Installation](#prerequisites)
- [Accessing Jellyfin](#accessing-jellyfin)
- [Mounting media libraries](#mounting-media-libraries)
- [User namespaces](#user-namespaces)
- [Hardware transcoding](#hardware-transcoding)
- [Testing the deployment](#testing-the-deployment)
- [Uninstalling](#uninstalling)
- [Configuration](#configuration)
- [Upgrading](#upgrading)

## Introduction

This chart deploys [Jellyfin](https://jellyfin.org/) into a
Kubernetes cluster. Jellyfin is a volunteer built, open-source media server.

## Prerequisites

- [Helm](https://helm.sh) 3
- A [Kubernetes](https://kubernetes.io/releases/) cluster with a dynamic
  provisioner (a default `StorageClass`), or pre-provisioned `PersistentVolume`s.
  The chart creates PVCs for config and cache via `volumeClaimTemplates`; set
  `persistence.config.storageClassName` / `persistence.cache.storageClassName`
  if you don't want the cluster default.
- An Ingress controller, only if you enable `ingress`.

## Installation

To get started, first add the helm repo and install Jellyfin:

```console
helm repo add jellyfin https://cfis.github.io/jellyfin-helm

helm upgrade --install jellyfin jellyfin/jellyfin --namespace jellyfin --create-namespace
```

## Accessing Jellyfin

The Service is headless (`clusterIP: None`) and no Ingress is created by default,
so the quickest way to reach a fresh install is a port-forward:

```console
kubectl -n jellyfin port-forward svc/jellyfin 8096:80
```

Then open <http://localhost:8096>. For permanent external access, enable and
configure the [ingress](#service--ingress) values instead.

> **Note:** DLNA is not supported. DLNA discovery uses multicast on the local
> network, which only reaches the pod with host networking, and the chart doesn't
> enable that. Use the Jellyfin apps instead. If you want DLNA functionality
> in the future please [open an issue](https://github.com/cfis/jellyfin-helm/issues).

## Mounting media libraries

Your media (movies, music, etc.) is mounted via `mediaVolumes`. Each key becomes a
volume mounted at `/media/<key>` inside the pod. You can either have the chart
provision a PVC, or reference an existing claim.

```yaml
mediaVolumes:
  # Chart-provisioned PVC, mounted at /media/movies
  movies:
    storageClassName: ""
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 1Ti
  # Reuse a PVC you already created, mounted at /media/music
  music:
    existingClaim: my-music-pvc
    readOnly: true
```

Point Jellyfin's library at `/media/movies`, `/media/music`, etc. when adding
libraries in the web UI.

Set `readOnly: true` on a volume to mount it read-only. Then a compromised or
misbehaving Jellyfin can't change or delete your media. Jellyfin only needs write
access to a library if you've turned on saving artwork, metadata (NFO files),
subtitles or lyrics into media folders in that library's settings, or want to delete
media from the web UI.

## User namespaces

Set `hostUsers: false` to run the pod in its own user namespace. The container's UIDs
are then mapped to a range on the node that nothing else uses, and its capabilities
only apply inside the container. A process that escapes the container lands on the
node as an unprivileged user. The kubelet mounts volumes with idmapped mounts, so files
keep their owners as seen from the node and Jellyfin reads and writes them as before.

This matters most if you run Jellyfin as root (for example, by changing
`podSecurityContext` to match your media's permissions). With the chart's defaults it
already runs as a non-root UID with all capabilities dropped, so the gain is smaller.

It's off by default because the pod won't start unless the whole stack supports it:

- Kubernetes 1.33 or later (user namespaces are on by default from then)
- containerd 2.0 or later, or CRI-O 1.25 or later
- Linux 6.3 or later
- Every volume on a filesystem that supports idmapped mounts: ext4, xfs, btrfs and
  tmpfs do; NFS doesn't

If you pass a GPU to Jellyfin for hardware transcoding, check that transcoding still
works: device access inside a user namespace depends on your runtime and device plugin.
NVIDIA NVENC/NVDEC through the GPU Operator with CDI works.

```yaml
hostUsers: false
```

See [User Namespaces](https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/)
in the Kubernetes docs.

## Hardware transcoding

Jellyfin can transcode on a GPU. The pod gets one through your GPU vendor's device
plugin: request the device in `resources.jellyfin.limits`, and Kubernetes schedules the
pod onto a node that has one and passes the device in. Then turn it on in Jellyfin under
Dashboard → Playback → Transcoding.

### NVIDIA

With the [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/)
or the NVIDIA device plugin:

```yaml
resources:
  jellyfin:
    limits:
      nvidia.com/gpu: 1
```

If your cluster runs GPU containers through a separate runtime rather than CDI, also
set `runtimeClassName: nvidia` (or whatever your RuntimeClass is called). The Jellyfin
image already sets `NVIDIA_DRIVER_CAPABILITIES=compute,video,utility`, which NVENC and
NVDEC need. Use `extraEnv` if your setup needs other variables.

In Jellyfin, pick **NVIDIA NVENC** as the hardware acceleration and tick the codecs your
GPU can decode.

### Intel and AMD

Use the [Intel GPU device plugin](https://github.com/intel/intel-device-plugins-for-kubernetes)
(`gpu.intel.com/i915`, or `gpu.intel.com/xe` on newer GPUs) or
[AMD's device plugin](https://github.com/ROCm/k8s-device-plugin) (`amd.com/gpu`) the same
way, and pick **Intel QuickSync** or **VAAPI** (Intel) or **VAAPI** (AMD; AMF is
Windows-only) in Jellyfin. The
render device usually belongs to a `render` group on the node: if Jellyfin can't open it,
add that group's GID to `podSecurityContext.supplementalGroups`. See your plugin's docs.

Don't mount `/dev/dri` with a `hostPath` volume instead. The container isn't allowed to
use a device it reaches that way unless it runs privileged.

## Testing the deployment

The chart ships a Helm test that checks the web endpoint responds:

```console
helm test jellyfin --namespace jellyfin
```

## Uninstalling

```console
helm uninstall jellyfin --namespace jellyfin
```

This does not remove the PVCs; they are left in place.

## Configuration

The following tables list the configurable parameters and their defaults. Override
them with `--set key=value` or a custom `-f values.yaml`.

### General

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `nameOverride` | string | `""` | Override the chart name used in resource names. |
| `fullnameOverride` | string | `""` | Override the fully qualified release name. |

### Image

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `image.registry` | string | `docker.io` | Image registry. |
| `image.account` | string | `jellyfin` | Registry account/namespace. |
| `image.name` | string | `jellyfin` | Image repository name. |
| `image.tag` | string | _chart `appVersion`_ | Image tag. Defaults to the chart's `appVersion` when unset. |
| `image.pullPolicy` | string | `IfNotPresent` | Image pull policy. |
| `image.imagePullSecrets` | list | `[]` | Secrets used to pull the image. |

### Workload

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `podAnnotations` | object | `{}` | Additional annotations on the pod. |
| `podLabels` | object | `{}` | Additional labels on the pod. |
| `strategy` | object | `{}` | StatefulSet `updateStrategy` (`RollingUpdate` or `OnDelete`). |
| `nodeSelector` | object | `{kubernetes.io/os: linux}` | Node selector for pod assignment. |
| `affinity` | object | `{}` | Pod affinity rules. |
| `tolerations` | list | `[]` | Pod tolerations. |
| `topologySpreadConstraints` | list | `[]` | Topology spread constraints. |
| `resources.jellyfin.requests` | object | `{cpu: 500m, memory: 512Mi}` | Container resource requests. |
| `resources.jellyfin.limits` | object | `{cpu: "2", memory: 6Gi}` | Container resource limits. |
| `runtimeClassName` | string | `""` | RuntimeClass for the pod, e.g. `nvidia`. See [Hardware transcoding](#hardware-transcoding). |
| `extraEnv` | list | `[]` | Extra environment variables for the jellyfin container (EnvVar objects). |
| `hostUsers` | bool | unset (shares the node's user namespace) | `false` runs the pod in its own user namespace. See [User namespaces](#user-namespaces). |
| `podSecurityContext` | object | runs as UID/GID `64710`, non-root, `RuntimeDefault` seccomp | Pod-level security context. |
| `containerSecurityContext` | object | drops all caps, read-only root FS, no privilege escalation, UID/GID `64710` | Container-level security context. |

### Storage

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `tmp.sizeLimit` | string | `""` (no limit) | Size limit for the disk-backed `/tmp` volume (root FS is read-only). SQLite needs about the size of `jellyfin.db` here when optimizing. |
| `persistence.config.storageClassName` | string | `nil` (cluster default) | StorageClass for the config PVC. |
| `persistence.config.accessModes` | list | `[ReadWriteOnce]` | Access modes for the config PVC. |
| `persistence.config.resources.requests.storage` | string | `250Mi` | Size of the config PVC. |
| `persistence.cache.storageClassName` | string | `nil` (cluster default) | StorageClass for the cache PVC. |
| `persistence.cache.accessModes` | list | `[ReadWriteOnce]` | Access modes for the cache PVC. |
| `persistence.cache.resources.requests.storage` | string | `2Gi` | Size of the cache PVC. |
| `mediaVolumes` | object | `{}` | Additional PVCs mounted under `/media/<key>` (e.g. movies, music). Set `readOnly: true` on an entry to mount it read-only. |

### ServiceAccount

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `serviceAccount.create` | bool | `false` | Create a dedicated ServiceAccount. |
| `serviceAccount.annotations` | object | `{}` | Annotations for the ServiceAccount. |
| `serviceAccount.automount` | bool | `false` | Mount the SA token in the pod (Jellyfin doesn't use the K8s API). |

### Service & Ingress

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `service.webport` | int | `80` | Service port for the web UI. |
| `ingress.enabled` | bool | `false` | Create an Ingress resource. |
| `ingress.className` | string | `""` | IngressClass name. |
| `ingress.annotations` | object | `{}` | Ingress annotations (e.g. cert-manager). |
| `ingress.host` | string | `jellyfin.local` | Hostname to route. |
| `ingress.path` | string | `/` | Ingress path. |
| `ingress.pathType` | string | `Prefix` | Ingress path type. |
| `ingress.tls` | bool | `false` | Enable TLS for `host`. |
| `ingress.tlsSecret` | string | `""` | TLS Secret name. Defaults to `<fullname>-tls` when empty. |

### Gateway API

An alternative to `ingress` using a Gateway API `HTTPRoute`. Requires the Gateway
API CRDs and an existing `Gateway` to attach to.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `httpRoute.enabled` | bool | `false` | Create an `HTTPRoute` for Jellyfin. |
| `httpRoute.annotations` | object | `{}` | Annotations for the HTTPRoute. |
| `httpRoute.parentRefs` | list | `[]` | References to the Gateway(s) the route attaches to. |
| `httpRoute.hostnames` | list | `[jellyfin.local]` | Hostnames the route matches. |
| `httpRoute.path` | string | `/` | Path prefix to match. |

### NetworkPolicy

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `networkPolicy.enabled` | bool | `false` | Create a NetworkPolicy for the pod. |
| `networkPolicy.allowExternal` | bool | `true` | Allow inbound from any source. When `false`, only pods labelled `<fullname>-client: "true"`. |
| `networkPolicy.allowAllOutbound` | bool | `true` | Allow all egress. When `false`, only DNS plus `networkPolicy.egress`. |
| `networkPolicy.ingress` | list | `[]` | Extra ingress rules appended to the policy. |
| `networkPolicy.egress` | list | `[]` | Extra egress rules (used when `allowAllOutbound` is `false`). |

## Upgrading

### Upgrading to 3.0.0 from 2.x

The `gateway` values key is renamed to `httpRoute`, the name most charts and
`helm create` use. If your values file sets `gateway`, rename it to `httpRoute`;
the settings under it are unchanged. Installing with the old key fails with a
message saying so.

### Upgrading to 2.0.0 from 1.x

This release upgrades Jellyfin from 10.11 to 12.4. Jellyfin 12.0 migrates its
database on first start and cannot be rolled back without restoring a backup.
Before upgrading, follow Jellyfin's
[Notes on Updating](https://github.com/jellyfin/jellyfin/releases/tag/v12.0)
in the 12.0 release notes.

`tmpfs.sizeLimit` has been replaced by `tmp.sizeLimit`. `/tmp` was a 10Mi
in-memory volume, which is too small for SQLite to optimize the database (it
failed with `database or disk is full`). It is now backed by the node's disk
with no size limit by default. If your values file sets `tmpfs.sizeLimit`,
remove it or rename it to `tmp.sizeLimit`.

### Upgrading to 1.0.0 from 0.4.x

This release bundles several fixes. Two of them need your attention before upgrading.

#### 1. The StatefulSet must be recreated once (selector fix)

Versions **0.4.2 and earlier** included the chart and app version labels
(`helm.sh/chart`, `app.kubernetes.io/version`) in the StatefulSet's
`spec.selector.matchLabels`. Because a StatefulSet's selector is immutable, any
release that changed the chart or Jellyfin version changed the selector and made
`helm upgrade` fail with:

```
cannot patch "jellyfin" with kind StatefulSet: StatefulSet.apps "jellyfin" is
invalid: spec: Forbidden: updates to statefulset spec for fields other than
'replicas', 'ordinals', 'template', 'updateStrategy', 'revisionHistoryLimit',
'persistentVolumeClaimRetentionPolicy' and 'minReadySeconds' are forbidden
```

This release uses only the stable `app.kubernetes.io/name` and
`app.kubernetes.io/instance` labels in the selector. Because the selector still
differs from what older releases deployed, you must recreate the StatefulSet
once. Delete it with `--cascade=orphan` so the running pod, PVCs, and your data
are left untouched — Helm then recreates the StatefulSet and re-adopts the pod:

```console
kubectl -n jellyfin delete statefulset jellyfin --cascade=orphan

helm upgrade --install jellyfin jellyfin/jellyfin --namespace jellyfin --create-namespace
```

Subsequent upgrades work normally with no manual steps.

#### 2. `persistence.*.enabled` has been removed

Earlier versions exposed `persistence.config.enabled` and
`persistence.cache.enabled` with a comment claiming that setting them to `false`
would fall back to an `emptyDir`. That never worked — a PVC was always created
regardless of the flag. The flag has been removed. Jellyfin's config and cache
are stateful and are always persisted.

If your values file sets either key, delete it. No behavior changes as a result.

#### 3. The `global.*` values have been removed

The `global:` block (`global.imageRegistry`, `global.imagePullSecrets`,
`global.commonLabels`, `global.debug`) has been removed. This chart is only used
standalone, so the umbrella-chart `global` layer was unused ceremony —
`imageRegistry` and `commonLabels`/`debug` were never wired to anything.

Image pull secrets now come from `image.imagePullSecrets` instead of
`global.imagePullSecrets`. If your values file sets `global.imagePullSecrets`,
move it to `image.imagePullSecrets`; any other `global.*` keys can be deleted.
