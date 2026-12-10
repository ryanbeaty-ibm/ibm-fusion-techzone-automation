# Lab 01 — Installation and Configuration

Install IBM Fusion, Fusion Data Foundation (Ceph), and an IBM Storage Scale client connected to the lab's existing external Scale server. The automation also tests persistent storage on both backends.

**Before you begin:** Complete the [Ansible server prerequisites](../prerequisites/). Use a disposable IBM TechZone reservation, not a production cluster. Obtain the [official IBM Lab 01 workbook](https://ibm.seismic.com/Link/Content/DCCQJXbBM6f698WB3hmQ8mGmcp78) (IBM or partner access may be required).

**Version:** v2.4 (validated). This is the current working Lab 01 automation, confirmed by the project maintainer.

## Step 1 — Reserve the TechZone environment

In IBM Technology Zone, select **IBM Fusion on OpenShift Virtualization**. At **Step 5 — Configuration**, use the following settings:

| Setting | Selection |
| --- | --- |
| OpenShift Cluster Version | 4.21 |
| Worker Node Count | 3 |
| Worker Node Flavor | 16 vCPU / 64 GB RAM / 300 GB ephemeral storage |
| VM Network CIDR | `10.10.10.0/24` (default) |
| OCP/Kubernetes Cluster Network | `10.128.0.0/14` (default) |
| OCP/Kubernetes Service Network | `172.30.0.0/16` (default) |

The template supplies three control-plane and three infrastructure nodes, for nine nodes total. Smaller 8-vCPU/32-GB workers left insufficient headroom in earlier trials. The 300-GB ephemeral disk is separate from the disposable Ceph disk required on each infrastructure node (minimum 400 GB, nonrotational).

## Step 2 — Download and extract the automation

Visit the **[GitHub Releases page](https://github.com/ryanbeaty-ibm/ibm-fusion-techzone-automation/releases)** to find the current and previous versions of the Lab 01 automation.

**Current validated version: v2.4.** Under the Lab 01 v2.4 release, expand **Assets** and download **`IBM-Fusion-Lab01-OneCommand-v2.4.zip`** to your Windows Downloads folder.

Do not download GitHub's automatically generated **Source code (zip)** or **Source code (tar.gz)** files; these are not the packaged installer.

In your SecureCRT **SFTP** session to Ubuntu:

```text
lcd C:\Users\YOUR_USERNAME\Downloads
cd /home/automation
put IBM-Fusion-Lab01-OneCommand-v2.4.zip
```

Replace `YOUR_USERNAME` and `/home/automation` with your actual Windows and Ubuntu account paths.

In your **Ubuntu SSH** session, extract into a new directory (choose a different directory if it already exists):

```bash
mkdir -p "$HOME/fusion-lab01-v2.4"
unzip "$HOME/IBM-Fusion-Lab01-OneCommand-v2.4.zip" -d "$HOME/fusion-lab01-v2.4"
cd "$HOME/fusion-lab01-v2.4"
ls -l install-lab01.sh
```

## Step 3 — Configure OpenShift access

From your TechZone reservation, select **Download kubeconfig**. Save it as `lab01.conf` in your Windows Downloads folder. In Ubuntu, ensure the destination directory exists:

```bash
mkdir -p "$HOME/.kube" && chmod 700 "$HOME/.kube"
```

In SecureCRT SFTP:

```text
lcd C:\Users\YOUR_USERNAME\Downloads
cd /home/automation/.kube
put lab01.conf
```

In Ubuntu SSH:

```bash
chmod 600 "$HOME/.kube/lab01.conf"
oc --kubeconfig="$HOME/.kube/lab01.conf" whoami
oc --kubeconfig="$HOME/.kube/lab01.conf" whoami --show-server
oc --kubeconfig="$HOME/.kube/lab01.conf" get nodes
```

Expect `system:admin`, the API endpoint of your current reservation and nine Ready nodes. Do not continue if the cluster is wrong.

## Step 4 — Collect the lab values

Open the TechZone reservation, scroll to **Environments**, expand **IBM Fusion on OpenShift Virtualization**, and find **OUTPUTS**.

| Value | Where to find it |
| --- | --- |
| Cluster ID | **Environment ID**, e.g. `itz-REPLACE_ME` |
| Kubeconfig | `$HOME/.kube/lab01.conf` from Step 3 |
| Scale host | **VM Remote Console** > existing `xxx-scale-2` / `xxx-scale-02` > **IP Address** (often `10.10.10.202`) |
| Ceph disk | Confirm the intentionally disposable, blank nonrotational disk on all three infrastructure nodes (often `/dev/vde`, at least 400 GB) |
| Scale GUI credentials | Official Lab 01 workbook, labeled pages 30 and 76; normally `csi-storage-gui-user` |

The existing Scale VM and filesystem `fs1` must already be deployed. Its REST GUI password is different from the TechZone Bastion Password or OpenShift admin password. Do not enter a password in a command line or Git file.

## Step 5 — Run the preflight check

In the extracted Ubuntu installer directory, substitute your actual cluster ID, Scale IP and confirmed Ceph disk. Use your own kubeconfig filename if different.

```bash
bash install-lab01.sh plan \
  --cluster itz-REPLACE_ME \
  --kubeconfig "$HOME/.kube/lab01.conf" \
  --scale-host REPLACE_WITH_EXISTING_SCALE_IP \
  --ceph-disk /dev/vde
```

This checks the selected cluster, OpenShift version, nodes, ClusterOperators and MachineConfigPools, and creates a local pinned workspace. It does not modify cluster resources or verify that the Ceph disk is blank. Disk qualification occurs before disk claims in deployment. Review the target before continuing.

## Step 6 — Run the installation

> **Warning:** Deployment can erase the selected Ceph disks on all three infrastructure nodes and reboot worker nodes. Use only an authorized, disposable lab and confirm the disk path and target cluster before running.

```bash
bash install-lab01.sh deploy \
  --cluster itz-REPLACE_ME \
  --kubeconfig "$HOME/.kube/lab01.conf" \
  --scale-host REPLACE_WITH_EXISTING_SCALE_IP \
  --ceph-disk /dev/vde \
  --claim-disks \
  --allow-worker-reboots
```

When prompted, accept or enter the Scale GUI username and enter the GUI password twice (hidden). v2.4 checks that the entries match and uses a temporary worker debug pod to authenticate against the read-only `/scalemgmt/v2/info` endpoint. A new credential must return HTTP 200 before being saved in local Ansible Vault material. The GET check does not establish all remote-registration permissions. Existing saved credentials are reused unless `--update-scale-credentials` is supplied.

Allow roughly 40 minutes in a healthy environment; duration varies. Keep the SSH session connected. The seven stages run automatically:

```mermaid
flowchart TD
    A[Install Fusion and Ceph] --> B[Test Ceph persistent storage]
    B --> C[Prepare Scale workers]
    C --> D[Install Scale operator and client]
    D --> E[Connect external Scale and test storage]
    E --> F[Final verification]
```

## Step 7 — Verify the installation

The expected final message is:

```text
PASS: ALL LAB 01 INSTALLATION AND STORAGE TEST STAGES.
```

The installer verifies Fusion, Ceph, three Scale client pods, external `fs1`, the `fusionfs1` StorageClass, and persistent-volume write/remount/SHA-256 checks on both backends. Optional read-only checks in Ubuntu:

```bash
export KUBECONFIG="$HOME/.kube/lab01.conf"
oc get nodes
oc get csv -n ibm-spectrum-fusion-ns
oc get pods -n ibm-spectrum-fusion-ns
oc get storageclusters.ocs.openshift.io -n openshift-storage
oc get pods -n openshift-storage | grep -E 'rook-ceph-osd|rook-ceph-operator'
oc get mcp scale
oc get pods -n ibm-spectrum-scale -l app.kubernetes.io/name=core -o wide
oc get remoteclusters.scale.spectrum.ibm.com -n ibm-spectrum-scale
oc get filesystems.scale.spectrum.ibm.com -n ibm-spectrum-scale
oc get storageclass fusionfs1 -o yaml
```

Expect healthy Fusion and Ceph, three ready Scale core pods, a registered external Scale cluster and mounted filesystem, and a `fusionfs1` StorageClass referencing that mounted filesystem. A persistent `Available=False` condition should be investigated even if I/O passes. This covers the installation/storage portion of Lab 01, not the entire workbook.

## Troubleshooting

<details>
<summary>Scale authentication errors or incorrect GUI password</summary>

Do not confuse the OpenShift `kubeadmin` password, Scale VM `itzuser` login (TechZone Bastion Password), and Scale GUI `csi-storage-gui-user` password (official workbook pages 30 and 76). Ubuntu may not reach the private Scale address even when OpenShift workers can.

In TechZone **VM Remote Console**, select the existing Scale VM, click **Console**, and use RDP (or VNC if offered) with `itzuser` and the Bastion Password. On the Scale Linux VM, use this read-only REST check with the correct host; curl prompts privately for the GUI password:

```bash
curl -ksS --connect-timeout 5 --max-time 15 -o /dev/null -w "HTTP %{http_code}\n" -u csi-storage-gui-user https://10.10.10.202/scalemgmt/v2/info
```

HTTP 200 confirms authentication to this endpoint; 401/403 means review the GUI credentials or permissions. HTTP 000/timeout means investigate connectivity. `-k` bypasses TLS verification for this controlled lab only. Avoid entering passwords into an interactive `oc debug` session, where input may be logged. Do not repeatedly guess passwords or reset a working account.

If only `scale-external` failed and all earlier stages passed, resume the existing pinned workspace from the same installer directory with the same original parameters:

```bash
bash install-lab01.sh deploy \
  --cluster itz-REPLACE_ME \
  --kubeconfig "$HOME/.kube/lab01.conf" \
  --scale-host REPLACE_WITH_EXISTING_SCALE_IP \
  --ceph-disk /dev/vde \
  --claim-disks \
  --allow-worker-reboots \
  --update-scale-credentials \
  --from scale-external
```

Both authorization flags are still required. Stop immediately if the output unexpectedly begins an earlier stage. If the v2.4 early authentication check failed before any stages ran, correct the credentials and rerun the normal deploy instead.

</details>

<details>
<summary>Preflight failure, workspace mismatch or unexpected cluster status</summary>

Check `oc whoami --show-server`, `oc get nodes`, `oc get clusterversion`, `oc get co` and `oc get mcp` using the explicit Lab 01 kubeconfig. All nodes and OpenShift operators must be healthy before proceeding. Do not bypass the health gate. A pinned workspace must match the original reservation and source; preserve old workspaces and use a fresh directory for a new source or reservation if needed. Never share raw logs, kubeconfig, Vault keys or Secrets. If an earlier deployment stage failed, inspect its error and reconcile the cluster before retrying; the external-Scale resume command is not a general rollback.

</details>

[Source code](source/) is provided for inspection. The versioned release package contains the installer and required reference files; you do not need to run individual playbooks.
