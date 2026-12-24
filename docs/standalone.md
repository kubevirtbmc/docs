# Standalone Mode

Besides the controller-managed deployment, the virtbmc agent can run as a self-contained binary. In standalone mode the agent talks to the Kubernetes API directly with a kubeconfig you provide, no `VirtualMachineBMC` CRD, no controller, and no cert-manager are required.

One process manages exactly one VirtualMachine.

## When to Use It

- Development and debugging against a live cluster from your workstation
- Lab environments where installing the CRD/controller is not an option
- CI setups (e.g. Metal3-style provisioning flows) that only need IPMI/Redfish endpoints in front of existing VMs
- In-cluster per-VM BMC pods where running the operator is not an option (multi-tenant or otherwise restricted clusters), see [Deploying in the Cluster](#deploying-in-the-cluster)

If you need multiple BMCs with lifecycle automation, use the [controller-managed deployment](getting-started.md) instead.

## Prerequisites

- A KubeVirt `VirtualMachine` already exists in the cluster
- A kubeconfig whose identity can manage that VM (see [RBAC](#rbac-requirements))
- [CDI](https://kubevirt.io/user-guide/storage/containerized_data_importer/) installed if you plan to use virtual media

### RBAC Requirements

The agent needs the following permissions in the VM's namespace (the `bmc.kubevirt.io` permissions used by the managed agent are **not** needed in standalone mode). They live in one `ClusterRole`, granted in each VM namespace by a `RoleBinding`, the same shape as the operator:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: virtbmc-standalone-role
rules:
  - apiGroups: ["kubevirt.io"]
    resources: ["virtualmachines"]
    verbs: ["get", "watch", "update", "patch"]
  - apiGroups: ["subresources.kubevirt.io"]
    resources: ["virtualmachines/start", "virtualmachines/stop", "virtualmachines/restart", "virtualmachineinstances/pause", "virtualmachineinstances/unpause"]
    verbs: ["update"]
  - apiGroups: ["kubevirt.io"]
    resources: ["virtualmachineinstances"]
    verbs: ["get", "watch"]
  - apiGroups: ["cdi.kubevirt.io"]
    resources: ["datavolumes"]
    verbs: ["create", "delete", "get"]
  # Only needed with --virtual-media-ca-bundle-configmap
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get"]
```

## Running

Build the binary:

```bash
git clone https://github.com/kubevirtbmc/kubevirtbmc.git
cd kubevirtbmc
go build -o bin/virtbmc cmd/virtbmc/main.go
```

Start the agent for VM `testvm` in namespace `default`:

```bash
export BMC_USERNAME=admin
export BMC_PASSWORD=admin123

./bin/virtbmc --standalone \
    --kubeconfig ~/.kube/config \
    --address 0.0.0.0 \
    --enable-ipmi \
    default testvm
```

The container image works too. Mount both the kubeconfig and a writable state
directory; IPMI needs host networking since it is UDP:

```bash
docker run --rm --network host \
    --user "$(id -u):$(id -g)" \
    -e BMC_USERNAME=admin -e BMC_PASSWORD=admin123 \
    -v "$HOME/.kube/config:/kubeconfig:ro" \
    -v "$PWD:/state" \
    kubevirtbmc/virtbmc:latest \
    --standalone \
    --kubeconfig /kubeconfig \
    --state-file /state/default_testvm.json \
    --enable-ipmi \
    default testvm
```

Then use it like any other BMC:

```bash
# IPMI
ipmitool -I lanplus -H 127.0.0.1 -p 10623 -U admin -P admin123 power status

# Redfish
curl -u admin:admin123 http://127.0.0.1:10080/redfish/v1/Systems/1
```

## Deploying in the Cluster

For restricted clusters, where an admin can create a one-time `ClusterRole` but installing a cluster-wide operator with CRDs and webhooks is not an option, each release ships a ready-made `standalone.yaml` next to the agent binaries:

```bash
curl -LO https://github.com/kubevirtbmc/kubevirtbmc/releases/latest/download/standalone.yaml
# Before applying, edit: the "default" namespace, the "testvm" VM name,
# and the credentials in the Secret.
kubectl apply -f standalone.yaml
```

The manifest contains a shared `ClusterRole` (`virtbmc-standalone-role`) that every standalone agent in the cluster binds through a namespaced `RoleBinding`, plus the per-VM `Secret`, `ServiceAccount`, `PersistentVolumeClaim`, `Deployment` and `Service`. The agent image is pinned to the release tag.

The PVC is not decoration: the state file under `/var/lib/virtbmc` is the only record of a pending boot override and of the VM's original boot order, and it must survive pod restarts. One agent per VM means one PVC per VM, so the request is intentionally small (100Mi).

## Flags

| Flag | Default | Description |
|---|---|---|
| `--config` | | YAML file supplying defaults for any flag below (keys are flag names, command line wins, see [Config File](#config-file)) |
| `--standalone` | `false` | Enable standalone mode |
| `--kubeconfig`, `-k` | in-cluster config, then `$KUBECONFIG` or `~/.kube/config` | Kubeconfig file used to reach the cluster |
| `--address`, `-a` | `127.0.0.1` | Listen address |
| `--redfish-port` | `10080` | Redfish listen port |
| `--ipmi-port` | `10623` | IPMI listen port |
| `--enable-ipmi` | `false` | Enable the IPMI simulator |
| `--state-file` | `./<ns>_<vm>.json` | Where boot override state is persisted |
| `--storage-class` | cluster default | StorageClass for virtual media DataVolumes |
| `--volume-mode` | CDI default | Volume mode for virtual media DataVolumes: `block` or `filesystem` |
| `--datavolume-size-margin` | `0` | Pad virtual media DataVolume size by this many percent (see [Padding the DataVolume Size](virtual-media.md#padding-the-datavolume-size)) |
| `--virtual-media-insecure-skip-verify` | `false` | Skip TLS certificate verification when fetching virtual media images over https (see [TLS for Private or Self-Signed HTTPS Images](virtual-media.md#tls-for-private-or-self-signed-https-images)) |
| `--virtual-media-ca-bundle-configmap` | | ConfigMap (in the VM's namespace, key `ca.pem`) with the CA bundle trusted when fetching virtual media images over https |

Credentials are always passed via the `BMC_USERNAME` and `BMC_PASSWORD` environment variables.

## Config File

`--config` points to a YAML file supplying defaults for any flag; keys are flag names, and anything passed on the command line overrides the file:

```yaml
# virtbmc.yaml
address: 0.0.0.0
enable-ipmi: true
storage-class: fast
volume-mode: block
datavolume-size-margin: 30
virtual-media-ca-bundle-configmap: my-image-server-ca
```

```bash
./bin/virtbmc --standalone \
    --kubeconfig ~/.kube/config \
    --config ./virtbmc.yaml \
    default testvm
```

Credentials are never read from the file, `BMC_USERNAME`/`BMC_PASSWORD` remain environment-only. A missing or unreadable file is an error, not a silent fallback to defaults.

## State File

The agent persists boot override state (e.g. a pending one-shot boot backup) to a local JSON file so the state survives agent restarts. By default the file is named after the managed VM in the current working directory, e.g. `./default_testvm.json`, which keeps concurrent agents for different VMs from colliding. Writes are atomic (temporary file + rename). When running the container image, pass `--state-file` under a writable bind mount as shown above; the in-cluster [release manifest](#deploying-in-the-cluster) wires it to a PVC for you.

Delete the file to reset the BMC to its default boot behavior.

!!! note

    One-shot boot restore runs in-process: after a one-shot boot override is consumed (detected via the VMI UID change), the agent patches the original boot order back onto the VM itself. If the override changed firmware, the agent also restores the complete original bootloader from the state file. Keep the agent running until the VM has rebooted once, or the restore happens on the next agent start.

## Differences from Controller-Managed Mode

- No `VirtualMachineBMC` CR is involved and no controller reconciles anything for you, locally you reach the agent directly at `--address` and its ports; in-cluster the [release manifest](#deploying-in-the-cluster) is plain YAML you own
- Boot override state lives in the local state file instead of the CR status
- Virtual media settings come from flags (`--storage-class`, `--volume-mode`, `--datavolume-size-margin`, `--virtual-media-insecure-skip-verify`, `--virtual-media-ca-bundle-configmap`) instead of the `VirtualMachineBMC` CR spec and annotations
- Nothing garbage-collects the agent; its lifecycle is yours to manage
