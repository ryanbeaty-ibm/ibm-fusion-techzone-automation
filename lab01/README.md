# Lab 01 — Installation and Configuration

**Current validated automation version: v2.4**

This lab installs IBM Fusion, Fusion Data Foundation (Ceph), and an IBM Storage Scale client connected to the existing external Scale server. It also tests persistent storage on both backends.

## Before you begin

1. Complete the [Ansible server prerequisites](../prerequisites/) if you have not already set up your Ubuntu Ansible server.
2. Obtain the [official IBM Lab 01 workbook](https://ibm.seismic.com/Link/Content/DCCQJXbBM6f698WB3hmQ8mGmcp78). IBM or partner access may be required.
3. Have your Windows computer, SecureCRT, Ubuntu server IP address, and Ubuntu login credentials available.

This guide uses three different working locations. Each section identifies where to perform its steps:

| Working location | What you use it for |
| --- | --- |
| Windows web browser | TechZone reservations and file downloads |
| SecureCRT SSH tab | Running Linux commands on the Ubuntu Ansible server |
| SecureCRT SFTP tab | Transferring files from Windows to Ubuntu |

> **Disposable lab only:** Never run this installer against a production cluster. Deployment can erase the selected Ceph disks and reboot worker nodes.

## Section 1 — Reserve the TechZone environment

**Location: Windows web browser**

1. Sign in to IBM Technology Zone.
2. Find the **IBM Fusion on OpenShift Virtualization** environment.
3. Start a new reservation.
4. In the reservation wizard, open **Step 5 — Configuration**.
5. Select the following values:

   | Setting | Selection |
   | --- | --- |
   | OpenShift Cluster Version | 4.21 |
   | Worker Node Count | 3 |
   | Worker Node Flavor | 16 vCPU / 64 GB RAM / 300 GB ephemeral storage |
   | VM Network CIDR | `10.10.10.0/24` (default) |
   | OCP/Kubernetes Cluster Network | `10.128.0.0/14` (default) |
   | OCP/Kubernetes Service Network | `172.30.0.0/16` (default) |

6. Complete and submit the reservation.
7. Wait until TechZone reports that the environment is ready. Keep the reservation page available; you will return to it later.

The reservation provides three control-plane nodes, three infrastructure nodes, and three worker nodes. Use the specified worker flavor; smaller workers left insufficient resources in earlier trials. The 300 GB ephemeral disk is not the separate disposable Ceph disk (minimum 400 GB, nonrotational) required on each infrastructure node.

**Checkpoint:** Your TechZone environment is ready and you can open its reservation details.

## Section 2 — Download the automation ZIP

**Location: Windows web browser**

1. Open the [GitHub Releases page](https://github.com/ryanbeaty-ibm/ibm-fusion-techzone-automation/releases).
2. Locate the Lab 01 **v2.4** release.
3. Expand **Assets** if the files are not already visible.
4. Click the following file to download it:

   `IBM-Fusion-Lab01-OneCommand-v2.4.zip`

5. Open Windows File Explorer and select **Downloads**.
6. Confirm that the ZIP file is present and note the folder path shown in the File Explorer address bar.

Do not extract the ZIP on Windows. Do not download the automatically generated **Source code (zip)** or **Source code (tar.gz)** files. Previous automation versions are also available on the Releases page, but the commands below use v2.4.

**Checkpoint:** The v2.4 installer ZIP is in your Windows Downloads folder.

## Section 3 — Connect to your Ansible server

**Location: SecureCRT on Windows**

1. Open SecureCRT.
2. Open your saved SSH session for the Ubuntu Ansible server. If you have not created a session, open **Quick Connect**, choose SSH2, enter your Ubuntu server IP address, port `22`, and Ubuntu username, then connect.
3. Sign in using your Ubuntu account credentials if prompted.
4. In the connected SSH tab, run:

   ```bash
   whoami
   echo "$HOME"
   ```

5. Record the home directory displayed. For the example account `automation`, it is `/home/automation`. If your account is different, use the actual path in later SFTP commands.
6. Right-click the connected SSH tab and select **Connect SFTP Tab** (called **Connect SFTP Session** in some versions). See [SecureCRT file transfer help](https://www.vandyke.com/support/tips/dragdropft.html) if needed.
7. Confirm a new tab opens with an `sftp>` prompt. Leave the original SSH tab open.

**Checkpoint:** You have two tabs connected to the same Ubuntu server: an SSH terminal and an SFTP terminal. The SFTP tab transfers files; the SSH tab runs Linux commands.

## Section 4 — Transfer the installer to Ubuntu

**Location: SecureCRT SFTP tab (`sftp>` prompt)**

Run each command separately, pressing Enter after each one. The commands do not include the `sftp>` prompt.

1. Set the local directory to your Windows Downloads folder. Replace `YOUR_USERNAME` with your Windows username, or use the actual folder path recorded in Section 2.

   ```text
   lcd "C:\Users\YOUR_USERNAME\Downloads"
   ```

2. Confirm the ZIP is in that local folder:

   ```text
   lls
   ```

3. Set the remote directory to your Ubuntu home directory. Replace `/home/automation` if Section 3 showed a different path.

   ```text
   cd /home/automation
   ```

4. Upload the ZIP:

   ```text
   put IBM-Fusion-Lab01-OneCommand-v2.4.zip
   ```

5. Confirm the file appears on the Ubuntu server:

   ```text
   ls
   ```

**Checkpoint:** The file `IBM-Fusion-Lab01-OneCommand-v2.4.zip` appears in the remote directory listing, and the transfer completed without errors.

## Section 5 — Extract the installer on Ubuntu

**Location: SecureCRT SSH tab (Ubuntu terminal)**

1. Click the original SSH tab. Do not run these commands in the SFTP tab or Windows PowerShell.
2. Go to your Ubuntu home directory:

   ```bash
   cd "$HOME"
   ```

3. Create a new installer directory:

   ```bash
   mkdir "$HOME/fusion-lab01-v2.4"
   ```

   If the directory already exists, stop and preserve it. Use a fresh directory name for a new installation, or follow the troubleshooting instructions for an existing workspace. If you change the directory name, use that name in all later commands.

4. Extract the ZIP into the new directory:

   ```bash
   unzip "$HOME/IBM-Fusion-Lab01-OneCommand-v2.4.zip" -d "$HOME/fusion-lab01-v2.4"
   ```

5. Enter the extracted installer directory:

   ```bash
   cd "$HOME/fusion-lab01-v2.4"
   ```

6. Verify the installer script is present:

   ```bash
   ls -l install-lab01.sh
   ```

**Checkpoint:** The `install-lab01.sh` file is listed. If it is missing, stop and check that you downloaded the correct release asset.

## Section 6 — Download the OpenShift kubeconfig

**Location: Windows web browser and File Explorer**

A kubeconfig is a file that allows the Ubuntu server to authenticate to and manage your OpenShift cluster. Treat it like a password.

1. Return to your TechZone reservation.
2. Find **Download kubeconfig** and click **Download**.
3. Save the file in your Windows Downloads folder with the exact name `lab01.conf`.
4. In File Explorer, open Downloads and confirm that the file is present. Enable **View > Show > File name extensions** if needed to verify that the filename is not `lab01.conf.txt`.

**Checkpoint:** The kubeconfig for the current reservation is saved as `lab01.conf` outside any Git repository.

## Section 7 — Transfer the kubeconfig to Ubuntu

1. **SecureCRT SSH tab:** Create a private directory to hold the kubeconfig:

   ```bash
   mkdir -p "$HOME/.kube" && chmod 700 "$HOME/.kube"
   ```

2. Click the SecureCRT **SFTP tab**.
3. Select the Windows Downloads folder (replace `YOUR_USERNAME` or use your actual folder path):

   ```text
   lcd "C:\Users\YOUR_USERNAME\Downloads"
   ```

4. Select the remote `.kube` directory (replace `/home/automation` with your Ubuntu home directory if different):

   ```text
   cd /home/automation/.kube
   ```

5. Upload the kubeconfig:

   ```text
   put lab01.conf
   ```

6. Click the original **SSH tab**.
7. Restrict access to the uploaded file:

   ```bash
   chmod 600 "$HOME/.kube/lab01.conf"
   ```

**Checkpoint:** The transfer completed without errors and the kubeconfig is stored at `$HOME/.kube/lab01.conf`. Never upload this file to GitHub or share it in a support message.

## Section 8 — Verify OpenShift connectivity

**Location: SecureCRT SSH tab**

1. Verify your OpenShift identity:

   ```bash
   oc --kubeconfig="$HOME/.kube/lab01.conf" whoami
   ```

   The lab normally returns `system:admin`.

2. Verify the API server:

   ```bash
   oc --kubeconfig="$HOME/.kube/lab01.conf" whoami --show-server
   ```

   Confirm that this is the API endpoint for your current TechZone reservation.

3. List the OpenShift nodes:

   ```bash
   oc --kubeconfig="$HOME/.kube/lab01.conf" get nodes
   ```

**Checkpoint:** The commands succeed, the API endpoint matches the intended reservation, and all nine nodes are Ready. Do not continue if the target cluster is wrong or a node is unhealthy.

## Section 9 — Collect the installation values

**Location: Windows web browser, official lab workbook, and Ubuntu as needed**

1. Open your TechZone reservation.
2. Scroll down to **Environments**.
3. Expand **IBM Fusion on OpenShift Virtualization**.
4. Under **OUTPUTS**, locate **Environment ID**. Record this value, such as `itz-REPLACE_ME`. It is the value for `--cluster`.
5. Under **OUTPUTS**, click **VM Remote Console**.
6. Locate the existing Scale virtual machine whose name ends in `-scale-2` or `-scale-02`.
7. Record that VM's **IP Address**. This is the value for `--scale-host` (often `10.10.10.202`). The Scale VM and external filesystem `fs1` must already exist; the installer does not create them.
8. Open the official IBM Lab 01 workbook. Locate the IBM Storage Scale GUI / REST API credentials on labeled pages 30 and 76. The username is normally `csi-storage-gui-user`. Have the matching password ready for Section 11.
9. Confirm the intentionally disposable, blank, nonrotational Ceph disk on **each of the three infrastructure nodes**. It is often `/dev/vde` and must be at least 400 GB. Use the lab's assigned disk; do not assume the example is correct. If you cannot positively identify the disk or the same correct device path on all three infrastructure nodes, stop and ask the lab administrator before deploying.

Record your values for the next sections:

| Installer argument | Your value | Example only |
| --- | --- | --- |
| `--cluster` | Your Environment ID | `itz-REPLACE_ME` |
| `--kubeconfig` | Your kubeconfig path | `$HOME/.kube/lab01.conf` |
| `--scale-host` | Existing Scale VM IP | `10.10.10.202` |
| `--ceph-disk` | Confirmed disposable disk | `/dev/vde` |

The Scale GUI password is not the TechZone Bastion Password or OpenShift admin password. Do not record passwords in Git, command lines, or shared notes.

**Checkpoint:** You have all four installer arguments and the Scale GUI credentials, and you have confirmed the intended disposable disks.

## Section 10 — Run the preflight check

**Location: SecureCRT SSH tab**

1. Return to the Ubuntu installer directory:

   ```bash
   cd "$HOME/fusion-lab01-v2.4"
   ```

2. Copy the command below into a text editor on Windows before running it. Replace `itz-REPLACE_ME` and `REPLACE_WITH_EXISTING_SCALE_IP` with your actual Section 9 values. Replace `/dev/vde` if your confirmed disk differs. Do not enter a password in this command.
3. Paste the edited command into the Ubuntu SSH terminal and press Enter:

   ```bash
   bash install-lab01.sh plan \
     --cluster itz-REPLACE_ME \
     --kubeconfig "$HOME/.kube/lab01.conf" \
     --scale-host REPLACE_WITH_EXISTING_SCALE_IP \
     --ceph-disk /dev/vde
   ```

4. Review the output. Confirm the cluster ID, kubeconfig, Scale host, and disk match the intended lab. Resolve any preflight failure before continuing.

The plan checks the target cluster, OpenShift version, nodes, ClusterOperators and MachineConfigPools, and creates a local pinned workspace. It does not modify cluster resources or confirm that the selected disks are blank. Disk eligibility is checked before disk claims during deployment.

**Checkpoint:** The plan finishes successfully and displays the correct target and parameters.

## Section 11 — Run the installation

**Location: SecureCRT SSH tab**

> **Warning:** The following command can erase the selected disks on all three Ceph infrastructure nodes and reboot worker nodes. Run it only against your authorized, disposable TechZone lab after confirming the target cluster and disks.

1. Stay in the same Ubuntu installer directory used for Section 10.
2. Copy the following command into a text editor. Enter the same cluster ID, kubeconfig, Scale host and confirmed disk used in the successful preflight. Leave both authorization flags in place only if you are authorized to erase the selected disks and allow worker reboots.
3. Paste the edited command into Ubuntu SSH and press Enter:

   ```bash
   bash install-lab01.sh deploy \
     --cluster itz-REPLACE_ME \
     --kubeconfig "$HOME/.kube/lab01.conf" \
     --scale-host REPLACE_WITH_EXISTING_SCALE_IP \
     --ceph-disk /dev/vde \
     --claim-disks \
     --allow-worker-reboots
   ```

4. At `Scale GUI username [csi-storage-gui-user]:`, press Enter to accept the default, or type the GUI username assigned to your lab and press Enter.
5. At `Scale GUI password (hidden):`, type the GUI password from the official lab workbook and press Enter. Characters will not appear on screen.
6. At `Confirm Scale GUI password (hidden):`, type the same password again and press Enter. The installer allows three attempts to match the entries.
7. The installer checks new or updated credentials using a temporary OpenShift worker debug pod. HTTP 200 from the read-only `/scalemgmt/v2/info` endpoint is required before the new credentials are saved. If authentication fails, stop and review the troubleshooting section. The check does not establish all remote-registration permissions.

   If you are reusing previously saved encrypted credentials, the prompts and early test are skipped unless `--update-scale-credentials` is supplied.

8. Keep the SSH connection open while the installation runs. Allow roughly 40 minutes in a healthy lab; actual duration varies. Do not interrupt an active installation just because the output pauses.

The automation runs these seven stages:

```mermaid
flowchart TD
    A[Install Fusion and Ceph] --> B[Test Ceph persistent storage]
    B --> C[Prepare Scale workers]
    C --> D[Install Scale operator]
    D --> E[Install Scale client]
    E --> F[Connect external Scale and test storage]
    F --> G[Final verification]
```

**Checkpoint:** All installation and storage test stages finish successfully. If a stage fails, do not blindly rerun the installation; use the troubleshooting section.

## Section 12 — Verify the installation

**Location: SecureCRT SSH tab**

1. At the end of the automation output, locate this success message:

   ```text
   PASS: ALL LAB 01 INSTALLATION AND STORAGE TEST STAGES.
   ```

2. If the message is missing or a stage reports a failure, review the error before continuing.
3. To perform additional read-only checks, select the Lab 01 kubeconfig in your Ubuntu terminal:

   ```bash
   export KUBECONFIG="$HOME/.kube/lab01.conf"
   ```

4. Check node health and Fusion:

   ```bash
   oc get nodes
   oc get csv -n ibm-spectrum-fusion-ns
   oc get pods -n ibm-spectrum-fusion-ns
   ```

5. Check Ceph storage:

   ```bash
   oc get storageclusters.ocs.openshift.io -n openshift-storage
   oc get pods -n openshift-storage | grep -E 'rook-ceph-osd|rook-ceph-operator'
   ```

6. Check the Scale clients, external cluster and mounted filesystem:

   ```bash
   oc get mcp scale
   oc get pods -n ibm-spectrum-scale -l app.kubernetes.io/name=core -o wide
   oc get remoteclusters.scale.spectrum.ibm.com -n ibm-spectrum-scale
   oc get filesystems.scale.spectrum.ibm.com -n ibm-spectrum-scale
   ```

7. Verify the Scale StorageClass:

   ```bash
   oc get storageclass fusionfs1 -o yaml
   ```

**Expected result:** Healthy Fusion and Ceph, three ready Scale core pods, a registered external Scale cluster, mounted external `fs1`, and a `fusionfs1` StorageClass referencing that mounted filesystem. The installer tests persistent-volume provisioning, write, remount, SHA-256 verification and cleanup on both storage backends. Investigate a persistent `Available=False` condition even if I/O passes.

**Lab 01 automation complete.** This covers the installation and persistent-storage portion of Lab 01, not every exercise in the official workbook. Continue with the workbook for any remaining exercises.

## Troubleshooting

<details>
<summary>Scale authentication errors or incorrect GUI password</summary>

Do not confuse the OpenShift `kubeadmin` password, Scale VM `itzuser` login (TechZone Bastion Password), and Scale GUI `csi-storage-gui-user` password (official workbook pages 30 and 76). Ubuntu may not reach the private Scale address even when OpenShift workers can.

1. In TechZone **VM Remote Console**, select the existing Scale VM.
2. Click **Console** and use RDP (or VNC if offered) with `itzuser` and the Bastion Password.
3. Open a terminal on the Scale Linux VM. Run the following read-only REST check, replacing `10.10.10.202` with the correct host and the username if different. Curl prompts privately for the GUI password:

   ```bash
   curl -ksS --connect-timeout 5 --max-time 15 -o /dev/null -w "HTTP %{http_code}\n" -u csi-storage-gui-user https://10.10.10.202/scalemgmt/v2/info
   ```

4. Interpret the result: HTTP 200 confirms authentication to this endpoint; 401/403 means review the GUI credentials or permissions; HTTP 000/timeout means investigate connectivity. `-k` bypasses TLS verification for this controlled lab only. Avoid entering passwords into an interactive `oc debug` session, where input may be logged. Do not repeatedly guess passwords or reset a working account.
5. If v2.4 failed its early authentication check before any installation stages ran, correct the credentials and rerun the normal deploy command in Section 11. If previously saved credentials need replacement, add `--update-scale-credentials`.
6. If **only** `scale-external` failed and every preceding stage passed, return to your original installer directory in Ubuntu SSH. Substitute the same original lab values and resume the pinned workspace using:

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

   Both authorization flags are still required. Stop immediately if the output unexpectedly begins an earlier stage. Do not use this recovery command for a failure in an earlier stage.

</details>

<details>
<summary>Preflight failure, workspace mismatch or unexpected cluster status</summary>

In Ubuntu SSH, use the explicit Lab 01 kubeconfig to check the cluster:

```bash
oc --kubeconfig="$HOME/.kube/lab01.conf" whoami --show-server
oc --kubeconfig="$HOME/.kube/lab01.conf" get nodes
oc --kubeconfig="$HOME/.kube/lab01.conf" get clusterversion
oc --kubeconfig="$HOME/.kube/lab01.conf" get co
oc --kubeconfig="$HOME/.kube/lab01.conf" get mcp
```

All nodes and OpenShift operators must be healthy before proceeding. Do not bypass the health gate. A pinned workspace must match the original reservation and source; preserve old workspaces and use a fresh directory for a new source or reservation if needed. Never share raw logs, kubeconfig, Vault keys or Secrets. If an earlier deployment stage failed, inspect its error and reconcile the cluster before retrying; the external-Scale resume command is not a general rollback.

</details>

[Source code](source/) is available for inspection. The versioned release package contains the installer and required reference files; you do not need to run individual playbooks.
