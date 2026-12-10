# Prerequisites — Ansible Server Setup

Complete this once before running the IBM Fusion Level 4 labs. If you already have a compatible Ubuntu server, skip to Step 2. The automation server connects to TechZone; it does not host OpenShift or IBM Fusion.

## Step 1 — Create an Ubuntu VM

Use any suitable hypervisor. For a Windows PC with Hyper-V, enable Hyper-V and hardware virtualization, download the [Ubuntu Server 24.04 LTS AMD64 ISO](https://ubuntu.com/download/server), and create a VM with these suggested settings:

| Setting | Recommended value |
| --- | --- |
| Generation (Hyper-V) | Generation 2 |
| CPU | 2 vCPU |
| Memory | 4 GB startup; dynamic 2–8 GB |
| Disk | 40 GB dynamically expanding VHDX |
| Network | External virtual switch with network access to TechZone |
| Secure Boot (Hyper-V) | Microsoft UEFI Certificate Authority |

In Hyper-V Manager, create or select an external virtual switch, create the Generation 2 VM, configure the settings above, mount the ISO and install Ubuntu Server. Select **OpenSSH server** during installation if offered. The examples use the Ubuntu username `automation`; substitute your own username if different.

## Step 2 — Install Ansible, Python and supporting tools

Run these commands in the Ubuntu terminal, not Windows PowerShell:

```bash
sudo apt update
sudo apt install -y ansible python3 python3-pip python3-venv python3-yaml jq git curl unzip openssl openssh-client openssh-server ca-certificates
sudo systemctl enable --now ssh
```

## Step 3 — Install the OpenShift CLI (`oc`)

Download the Linux AMD64 client matching your target OpenShift version from the OpenShift web console (**? > Command line tools**). Transfer the archive to Ubuntu if you downloaded it on Windows. In the directory containing the archive, run:

```bash
tar -xzf openshift-client-linux*.tar.gz
sudo install -m 0755 oc /usr/local/bin/oc
oc version --client
```

Use the actual filename if it differs; make sure the wildcard matches only the intended archive.

## Step 4 — Verify your Ansible server

```bash
python3 --version
ansible --version
ansible-playbook --version
ansible-vault --version
python3 -c 'import yaml; print("PyYAML available")'
jq --version
git --version
openssl version
oc version --client
ip -br address
```

All tools should return a version or the expected confirmation. Your automation VM must reach the TechZone OpenShift API and any required package repositories.

## Step 5 — Connect from your workstation

Use SecureCRT or another SSH client to connect to the Ubuntu VM's IP address. For file transfers, use SecureCRT SFTP or an equivalent secure transfer client. In Ubuntu, prepare a directory for your future lab kubeconfigs:

```bash
mkdir -p "$HOME/.kube" && chmod 700 "$HOME/.kube"
```

Keep kubeconfigs and credentials out of Git. You will obtain the specific kubeconfig and reservation details in each lab.

**Setup complete.** Continue to [Lab 01 — Installation and Configuration](../lab01/) or [Lab 02 — Backup and Restore](../lab02/).
