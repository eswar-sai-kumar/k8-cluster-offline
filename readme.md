# Kubernetes Offline Cluster Setup - Ansible Automation

> **Kubernetes Version:** v1.29.15 | **OS:** Ubuntu 24.04.3 LTS 

## Overview

This guide covers the complete Ansible automation of an offline Kubernetes cluster setup, including all errors encountered during the process, their root causes, and applied fixes. It serves as both a runbook and a knowledge-transfer guide.

## Cluster Configuration

| Property | Value |
|---|---|
| Kubernetes Version | v1.29.15 |
| Operating System | Ubuntu 24.04.3 LTS |
| Master Node | 172.16.19.62 (zuzvm02) |
| Worker Node | 172.16.19.63 (zuzvm03) |
| Container Runtime | containerd v1.7.28 |
| CNI Plugin | Flannel v0.24.0 |
| Internet Access | None (fully offline) |
| Ansible Control Node | Master node only |

---

## Architecture Overview

The cluster uses a two-node architecture with all components installed offline. Packages and container images are downloaded on a Windows machine with internet access, then transferred directly to both Linux nodes via SCP before Ansible runs any automation.

| Component | Master (zuzvm02) | Worker (zuzvm03) |
|---|---|---|
| IP Address | 172.16.19.62 | 172.16.19.63 |
| Role | control-plane | worker |
| Ansible | Installed (control node) | NOT required |
| CPU | 4 cores | 4 cores |
| RAM | 23 GB | 23 GB |
| Disk | 97 GB | 97 GB |

> **Key Concept:** Ansible does NOT need to be installed on the worker node. It is only installed on the master. Ansible connects to the worker via SSH and uses Python (pre-installed on Ubuntu 24.04) to execute tasks remotely.

### Workflow Summary

1. Download all packages and container images on Windows using Docker Desktop
2. Transfer files directly from Windows to both master and worker via SCP (separate transfers — no master-to-worker relay)
3. Install Ansible on master node only (offline via pip wheels)
4. Set up SSH key-based authentication from master to worker
5. Run Ansible playbook from master — common role targets both nodes simultaneously
6. Run master role to initialize cluster, Flannel CNI, and wait for Ready state
7. Run worker join tasks via Ansible `delegate_to` — worker joins from master's control

---

## Phase 1 — Download Packages on Windows

All download steps are performed on a Windows machine with internet access. Docker Desktop is used to create a temporary Ubuntu container as a download station.

### Step 1: Start the Download Container

```powershell
# In Windows PowerShell
docker run -it --name k8s-downloader -v C:\k8s-packages:/packages ubuntu:24.04 bash

# If container already exists from a previous run:
docker rm k8s-downloader
docker run -it --name k8s-downloader -v C:\k8s-packages:/packages ubuntu:24.04 bash
```

> `C:\k8s-packages` on Windows is mounted as `/packages` inside the container.

### Step 2: Install Download Tools Inside Container

```bash
apt-get update
apt-get install -y apt-transport-https curl wget gnupg2
```

### Step 3: Add Kubernetes Repository and Download All Packages

```bash
mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | gpg --dearmor \
  -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | \
  tee /etc/apt/sources.list.d/kubernetes.list

apt-get update

# Kubernetes packages
mkdir -p /packages/k8s-debs && cd /packages/k8s-debs
apt-get download kubeadm kubelet kubectl kubernetes-cni cri-tools

# containerd packages
mkdir -p /packages/containerd-debs && cd /packages/containerd-debs
apt-get download containerd runc

# Dependency packages
mkdir -p /packages/deps-debs && cd /packages/deps-debs
apt-get download socat conntrack ebtables ipset iptables kmod libbsd0 libedit2 \
  libgdbm-compat4t64 libgdbm6t64 libip4tc2 libip6tc2 libipset13 libjansson4 \
  libkmod2 libmnl0 libnetfilter-conntrack3 libnfnetlink0 libnftables1 libnftnl11 \
  libperl5.38t64 libwrap0 libxtables12 netbase nftables perl perl-modules-5.38

# CNI plugins
mkdir -p /packages/cni && cd /packages/cni
wget https://github.com/containernetworking/plugins/releases/download/v1.4.0/cni-plugins-linux-amd64-v1.4.0.tgz

# Flannel
mkdir -p /packages/flannel && cd /packages/flannel
wget https://github.com/flannel-io/flannel/releases/download/v0.24.0/flannel-v0.24.0-linux-amd64.tar.gz
wget https://raw.githubusercontent.com/flannel-io/flannel/v0.24.0/Documentation/kube-flannel.yml

exit
```

### Step 4: Pull and Save Container Images (PowerShell)

```powershell
docker pull registry.k8s.io/kube-apiserver:v1.29.15
docker pull registry.k8s.io/kube-controller-manager:v1.29.15
docker pull registry.k8s.io/kube-scheduler:v1.29.15
docker pull registry.k8s.io/kube-proxy:v1.29.15
docker pull registry.k8s.io/pause:3.9
docker pull registry.k8s.io/etcd:3.5.12-0
docker pull registry.k8s.io/coredns/coredns:v1.11.1
docker pull flannel/flannel:v0.24.0
docker pull flannel/flannel-cni-plugin:v1.4.0-flannel1

mkdir C:\k8s-packages\images
docker save -o C:\k8s-packages\images\k8s-images.tar `
  registry.k8s.io/kube-apiserver:v1.29.15 `
  registry.k8s.io/kube-controller-manager:v1.29.15 `
  registry.k8s.io/kube-scheduler:v1.29.15 `
  registry.k8s.io/kube-proxy:v1.29.15 `
  registry.k8s.io/pause:3.9 `
  registry.k8s.io/etcd:3.5.12-0 `
  registry.k8s.io/coredns/coredns:v1.11.1 `
  flannel/flannel:v0.24.0 `
  flannel/flannel-cni-plugin:v1.4.0-flannel1
```

### Step 5: Transfer Files from Windows to Both Nodes

> **Important:** Transfer files directly from Windows to both nodes. Do NOT relay via master — transfers must be independent.

```powershell
# ── To Master (172.16.19.62) ──────────────────────────────────────────
scp -r C:\k8s-packages\deps-debs zuzadm@172.16.19.62:/home/zuzadm/
scp -r C:\k8s-packages\containerd-debs zuzadm@172.16.19.62:/home/zuzadm/
scp -r C:\k8s-packages\k8s-debs zuzadm@172.16.19.62:/home/zuzadm/
scp -r C:\k8s-packages\cni zuzadm@172.16.19.62:/home/zuzadm/
scp -r C:\k8s-packages\flannel zuzadm@172.16.19.62:/home/zuzadm/
scp C:\k8s-packages\images\k8s-images.tar zuzadm@172.16.19.62:/home/zuzadm/

# ── To Worker (172.16.19.63) — Note: no flannel folder needed ─────────
scp -r C:\k8s-packages\deps-debs zuzadm@172.16.19.63:/home/zuzadm/
scp -r C:\k8s-packages\containerd-debs zuzadm@172.16.19.63:/home/zuzadm/
scp -r C:\k8s-packages\k8s-debs zuzadm@172.16.19.63:/home/zuzadm/
scp -r C:\k8s-packages\cni zuzadm@172.16.19.63:/home/zuzadm/
scp C:\k8s-packages\images\k8s-images.tar zuzadm@172.16.19.63:/home/zuzadm/
```

---

## Phase 2 — Installing Ansible on Master (Offline)

### Step 1: Download Ansible Wheels on Windows

```bash
# In the Docker download container
apt-get install -y python3-pip
mkdir -p /packages/ansible-wheels
pip3 download ansible --dest /packages/ansible-wheels
exit

# Transfer to master from PowerShell
scp -r C:\k8s-packages\ansible-wheels zuzadm@172.16.19.62:/home/zuzadm/
```

### Step 2: Install Ansible on Master

```bash
# On master node
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y python3-pip

cd ~/ansible-wheels
pip3 install --no-index --find-links=. ansible --break-system-packages

# Add Ansible to PATH
echo 'export PATH=$PATH:/home/zuzadm/.local/bin' >> ~/.bashrc
source ~/.bashrc

# Verify
ansible --version
```

### Errors & Fixes

**Error: Timezone Prompt blocked `apt-get install`**
- **Cause:** The `tzdata` package prompts for timezone interactively, blocking non-interactive execution.
- **Fix:** Use `DEBIAN_FRONTEND=noninteractive` to suppress all prompts.

**Error: `ansible` command not found after pip install**
- **Cause:** pip3 installed Ansible to `/home/zuzadm/.local/bin` which was not in the system PATH.
- **Fix:** Add the local bin directory to PATH permanently:
  ```bash
  echo 'export PATH=$PATH:/home/zuzadm/.local/bin' >> ~/.bashrc
  source ~/.bashrc
  ```

---

## Phase 3 — Ansible Project Setup & SSH Authentication

### Step 1: Create Project Directory Structure

```bash
mkdir -p ~/k8s-ansible/{inventory,roles,group_vars}
cd ~/k8s-ansible
```

### Step 2: Create Inventory File

```ini
# inventory/hosts.ini
[master]
172.16.19.62 ansible_user=zuzadm ansible_connection=local

[worker]
172.16.19.63 ansible_user=zuzadm ansible_ssh_private_key_file=~/.ssh/id_rsa

[k8s_cluster:children]
master
worker
```

### Step 3: Create ansible.cfg

```ini
[defaults]
inventory = inventory/hosts.ini
remote_user = zuzadm
host_key_checking = False
interpreter_python = /usr/bin/python3
```

> `interpreter_python = /usr/bin/python3` suppresses the Python interpreter discovery warning.

### Step 4: Set Up SSH Key Authentication

```bash
# Generate SSH key on master (press Enter for all prompts)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""

# Copy public key to worker (enter worker password when prompted)
ssh-copy-id zuzadm@172.16.19.63

# Verify both nodes respond
ansible all -m ping
```

### Error: SSH Key Not Found

- **Cause:** The SSH key pair had not been generated yet on the master node.
- **Fix:** Generate the key first, then copy it to the worker:
  ```bash
  ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
  ssh-copy-id zuzadm@172.16.19.63
  ```

---

## Phase 4 — Common Role (Both Nodes)

The common role runs on both master and worker simultaneously. It handles all system-level configuration.

**Tasks executed on both nodes:**
- Install dependency packages (libmnl0, iptables, conntrack, socat, etc.)
- Install runc and containerd
- Configure containerd with `SystemdCgroup=true` and `pause:3.9` sandbox image
- Enable and restart containerd service
- Load kernel modules: `overlay`, `br_netfilter`
- Configure sysctl networking settings for Kubernetes
- Disable swap permanently
- Install Kubernetes packages in correct order: `kubernetes-cni → cri-tools → kubelet → kubeadm → kubectl`
- Enable kubelet service
- Import container images from `k8s-images.tar` into containerd
- Extract CNI plugins to `/opt/cni/bin`

### Running the Common Role

```bash
cd ~/k8s-ansible
ansible-playbook site.yml --ask-become-pass

# Expected result:
# 172.16.19.62 : ok=13 changed=11 unreachable=0 failed=0
# 172.16.19.63 : ok=13 changed=11 unreachable=0 failed=0
```

### Errors & Fixes

**Error: Packages not found on nodes (`deps-debs: No such file or directory`)**
- **Cause:** Playbook was run before packages were transferred from Windows.
- **Fix:** Always transfer all packages BEFORE running the playbook. Verify first:
  ```bash
  ls ~/deps-debs ~/containerd-debs ~/k8s-debs ~/cni ~/flannel ~/k8s-images.tar
  ssh zuzadm@172.16.19.63 "ls ~/deps-debs ~/containerd-debs ~/k8s-debs ~/cni ~/k8s-images.tar"
  ```

**Error: `sudo: a password is required` (become fail)**
- **Cause:** Ansible uses `become: true` but no password was provided.
- **Fix:** Always run with `--ask-become-pass`, or configure passwordless sudo:
  ```bash
  ansible-playbook site.yml --ask-become-pass
  # OR
  echo "zuzadm ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/zuzadm
  ```

---

## Phase 5 — Master Role (Cluster Initialization)

The master role runs only on the master node. It initializes the cluster, configures kubectl access, and installs Flannel CNI.

**Tasks executed on master only:**
- Reset any previous cluster state (`kubeadm reset` + cleanup directories)
- Run `kubeadm init` with master IP and pod CIDR
- Save full kubeadm init output to `kubeadm-init.log`
- Extract worker join command and save to `join-command.sh`
- Configure kubectl access for zuzadm user (`~/.kube/config`)
- Extract and install Flannel binary to `/usr/local/bin/`
- Apply Flannel DaemonSet manifest via kubectl
- Restart containerd and kubelet to activate CNI
- Wait (with retries) until master node reaches Ready state

### Running the Master Role

```bash
cd ~/k8s-ansible
ansible-playbook site.yml --ask-become-pass --start-at-task="Reset any previous cluster state"
```

### Errors & Fixes

**Error: `regex_search` returned empty — join command not saved**
- **Cause:** Jinja2 `regex_search` filter failed to match the multiline join command (split across two lines with a backslash).
- **Fix:** Save the full kubeadm init stdout to a log file first, then use grep to extract:
  ```yaml
  - name: Save full kubeadm init output
    ansible.builtin.copy:
      content: "{{ kubeadm_init.stdout }}"
      dest: /home/zuzadm/kubeadm-init.log

  - name: Extract and save join command
    ansible.builtin.shell: |
      grep -A2 "kubeadm join" /home/zuzadm/kubeadm-init.log \
      | grep -v "^--$" > /home/zuzadm/join-command.sh
      chmod +x /home/zuzadm/join-command.sh
  ```

**Error: Configure kubectl task hung for 5+ minutes**
- **Cause:** The `sudo cp -i` flag (interactive) was waiting for confirmation before overwriting an existing file. Ansible runs non-interactively, so it waited indefinitely.
- **Fix:** Change `sudo cp -i` to `sudo cp -f` (force overwrite, no prompt):
  ```yaml
  - name: Configure kubectl for zuzadm
    ansible.builtin.shell: |
      mkdir -p /home/zuzadm/.kube
      sudo cp -f /etc/kubernetes/admin.conf /home/zuzadm/.kube/config
      sudo chown $(id -u zuzadm):$(id -g zuzadm) /home/zuzadm/.kube/config
  ```

**Error: Master stayed `NotReady` after Flannel (`cni plugin not initialized`)**
- **Cause:** Flannel wrote the CNI config to `/etc/cni/net.d/10-flannel.conflist`, but containerd and kubelet had not picked it up yet.
- **Fix:** Restart both containerd and kubelet after applying Flannel:
  ```bash
  ansible all -m shell -a "systemctl restart containerd && systemctl restart kubelet" \
    --become --ask-become-pass
  ```

---

## Phase 6 — Worker Node Join

The worker join is handled entirely from the master node using Ansible's `delegate_to` feature.

> **Key Concept:** `delegate_to` allows an Ansible task to run on a different host than the one being iterated over. The play targets master, but individual tasks are delegated to the worker — no manual SSH into the worker is needed.

### Worker Join Play in `site.yml`

```yaml
- name: Join worker to cluster
  hosts: master
  become: true
  tasks:
    - name: Get join command
      ansible.builtin.shell: cat /home/zuzadm/join-command.sh
      register: join_command

    - name: Reset worker node first
      ansible.builtin.shell: |
        sudo kubeadm reset -f
        sudo rm -rf /etc/kubernetes /var/lib/kubelet /etc/cni/net.d
      delegate_to: 172.16.19.63

    - name: Copy join command to worker
      ansible.builtin.copy:
        content: "{{ join_command.stdout }}"
        dest: /home/zuzadm/join-command.sh
        mode: '0755'
      delegate_to: 172.16.19.63

    - name: Run join command on worker
      ansible.builtin.shell: sudo bash /home/zuzadm/join-command.sh
      delegate_to: 172.16.19.63

    - name: Restart containerd and kubelet on worker
      ansible.builtin.systemd:
        name: "{{ item }}"
        state: restarted
      loop:
        - containerd
        - kubelet
      delegate_to: 172.16.19.63
```

### Errors & Fixes

**Error: Worker join failed — files already exist (`kubelet.conf already exists`)**
- **Cause:** Leftover Kubernetes files from a previous join attempt. kubeadm refuses to run if existing cluster configuration is detected.
- **Fix:** Add a reset task before the join command (already included in the play above).

**Error: Worker `NotReady` after join (3+ minutes)**
- **Cause:** Same CNI initialization issue as master — containerd and kubelet had not picked up the Flannel CNI config.
- **Fix:** Restart services on worker via Ansible:
  ```bash
  ansible worker -m shell \
    -a "systemctl restart containerd && systemctl restart kubelet" \
    --become --ask-become-pass
  ```

**Error: Direct SSH sudo failed on worker (`sudo: a terminal is required`)**
- **Cause:** sudo requires a TTY by default; a plain SSH session without `-t` does not allocate a PTY.
- **Fix:** Always use Ansible for remote sudo operations instead of direct SSH:
  ```bash
  # WRONG - will fail:
  ssh zuzadm@172.16.19.63 "sudo systemctl restart kubelet"

  # CORRECT - use Ansible become:
  ansible worker -m systemd -a "name=kubelet state=restarted" --become --ask-become-pass
  ```

---

## Phase 7 — Cluster Verification

```bash
# Check all nodes are Ready
kubectl get nodes -o wide

# Check all control plane pods are Running
kubectl get pods -n kube-system

# Check Flannel pods (one per node)
kubectl get pods -n kube-flannel

# Check cluster endpoint
kubectl cluster-info

# Test pod scheduling (uses offline image)
kubectl run test-pod --image=registry.k8s.io/pause:3.9 --restart=Never
kubectl get pods -o wide
kubectl delete pod test-pod
```

### Expected Final Output

```
NAME      STATUS   ROLES           AGE   VERSION    INTERNAL-IP
zuzvm02   Ready    control-plane   19m   v1.29.15   172.16.19.62
zuzvm03   Ready    <none>           4m   v1.29.15   172.16.19.63

NAME                                   READY   STATUS
coredns-76f75df574-crbnf               1/1     Running
coredns-76f75df574-zs2pm               1/1     Running
etcd-zuzvm02                           1/1     Running
kube-apiserver-zuzvm02                 1/1     Running
kube-controller-manager-zuzvm02        1/1     Running
kube-proxy-7djsg                       1/1     Running  (worker)
kube-proxy-qzqdj                       1/1     Running  (master)
kube-scheduler-zuzvm02                 1/1     Running
kube-flannel-ds-4mg9t                  1/1     Running  (master)
kube-flannel-ds-n264n                  1/1     Running  (worker)
test-pod                               1/1     Running  10.244.1.4  zuzvm03
```

---

## Final Ansible File Structure

```
k8s-ansible/
├── ansible.cfg              # Ansible configuration
├── site.yml                 # Main playbook (all phases)
├── inventory/
│   └── hosts.ini            # Master and worker inventory
└── roles/
    ├── common/
    │   └── tasks/main.yml   # Runs on BOTH nodes
    └── master/
        └── tasks/main.yml   # Runs on master ONLY
```

### `site.yml` — Main Playbook

```yaml
---
- name: Apply common configuration to all nodes
  hosts: k8s_cluster
  become: true
  roles:
    - common

- name: Initialize Kubernetes master
  hosts: master
  become: true
  roles:
    - master

- name: Join worker to cluster
  hosts: master
  become: true
  tasks:
    - name: Get join command
      ansible.builtin.shell: cat /home/zuzadm/join-command.sh
      register: join_command

    - name: Reset worker node first
      ansible.builtin.shell: |
        sudo kubeadm reset -f
        sudo rm -rf /etc/kubernetes /var/lib/kubelet /etc/cni/net.d
      delegate_to: 172.16.19.63

    - name: Copy join command to worker
      ansible.builtin.copy:
        content: "{{ join_command.stdout }}"
        dest: /home/zuzadm/join-command.sh
        mode: '0755'
      delegate_to: 172.16.19.63

    - name: Run join command on worker
      ansible.builtin.shell: sudo bash /home/zuzadm/join-command.sh
      delegate_to: 172.16.19.63

    - name: Restart services on worker
      ansible.builtin.systemd:
        name: "{{ item }}"
        state: restarted
      loop: [containerd, kubelet]
      delegate_to: 172.16.19.63
```

---

## Complete Error Reference

| # | Error | Cause | Fix |
|---|---|---|---|
| 1 | Timezone prompt blocked `apt-get install` | `tzdata` prompts interactively by default | Use `DEBIAN_FRONTEND=noninteractive` |
| 2 | `ansible` not found after pip install | `/home/zuzadm/.local/bin` not in PATH | Add to `~/.bashrc`: `export PATH=$PATH:/home/zuzadm/.local/bin` |
| 3 | SSH key not found: `/home/zuzadm/.ssh/id_rsa` | SSH key pair not generated before running ping | Run `ssh-keygen` then `ssh-copy-id` to worker |
| 4 | `deps-debs: No such file or directory` | Playbook ran before SCP transfers completed | Transfer all files from Windows before running playbook |
| 5 | `sudo: a password is required` (become fail) | Missing `--ask-become-pass` flag | Always run with: `ansible-playbook site.yml --ask-become-pass` |
| 6 | `src (or content) is required` — join command empty | `regex_search` failed to match multiline join command | Save full stdout to log file; use grep to extract join command |
| 7 | Configure kubectl task hung 5+ minutes | `sudo cp -i` waits for interactive overwrite confirmation | Change to `sudo cp -f` (force, no prompt) |
| 8 | Master `NotReady`: cni plugin not initialized | containerd/kubelet did not pick up Flannel CNI config | Restart containerd + kubelet after applying Flannel manifest |
| 9 | Worker join failed: `kubelet.conf already exists` | Previous join attempt left files on worker | Add `kubeadm reset -f` + `rm -rf` before join command |
| 10 | Worker `NotReady` after join (3+ minutes) | Same CNI initialization issue as master | Restart containerd + kubelet on worker via Ansible |
| 11 | `sudo: a terminal is required` (direct SSH fail) | sudo needs TTY; plain SSH does not allocate one | Use Ansible with `--become` instead of direct SSH sudo |

---

## Key Lessons Learned

| Lesson | Detail |
|---|---|
| Ansible only needed on control node | Worker only needs SSH + Python3 (Ubuntu default). Never install Ansible on worker. |
| Transfer files before running playbook | Ansible cannot transfer files for you if tasks assume they already exist on nodes. |
| Avoid interactive flags in automation | `cp -i`, `apt-get` without `DEBIAN_FRONTEND` — any interactive prompt will hang the playbook. |
| Restart services after CNI installation | Both containerd and kubelet must be restarted after Flannel writes the CNI config for nodes to become Ready. |
| Use Ansible for remote sudo | Direct SSH sudo fails without a TTY. Always use Ansible `become` mechanism for remote privilege escalation. |
| Reset worker before re-joining | `kubeadm join` fails if previous state exists. Always reset with `kubeadm reset -f` and remove `/etc/kubernetes`. |
| `delegate_to` for cross-node tasks | Use `delegate_to` in plays targeting master to run tasks on worker — eliminates need for separate worker SSH sessions. |
| Save multiline output before parsing | Jinja2 `regex_search` on multiline kubeadm output is unreliable. Save full stdout to file first, then use grep. |

---

**Final Status:** Kubernetes cluster fully operational. Both nodes Ready. All system pods Running. Test pod scheduled on worker successfully. Cluster accessible at `https://172.16.19.62:6443`
