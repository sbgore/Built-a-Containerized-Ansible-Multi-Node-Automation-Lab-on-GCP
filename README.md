# 📦 Containerized Ansible Multi-Node Lab using Docker

## 📖 Project Overview

This project demonstrates how to build a lightweight multi-node Ansible automation lab using Docker containers instead of multiple virtual machines.

The setup includes:

* One Ansible Control Node (`ansible-master`)
* Two Managed Nodes (`target1`, `target2`)
* SSH-based agentless communication
* Automated software deployment using Ansible Playbooks

The entire environment runs inside a single Ubuntu 24.04 LTS VM hosted on Google Cloud Platform (GCP).

---

# 🏗️ Architecture

```text
+-----------------------------------------------------------+
| Ubuntu 24.04 LTS VM (GCP)                                 |
|                                                           |
|  +-------------------+                                    |
|  |  ansible-master   |                                    |
|  |  (Control Node)   |                                    |
|  +-------------------+                                    |
|          |                                                 |
|    SSH Connections                                         |
|          |                                                 |
|  +---------------+      +---------------+                  |
|  |   target1     |      |   target2     |                  |
|  | Managed Node  |      | Managed Node  |                  |
|  +---------------+      +---------------+                  |
|                                                           |
+-----------------------------------------------------------+
```

---

# 🛠️ Technologies Used

* Ubuntu 24.04 LTS
* Docker
* Ansible
* OpenSSH
* Python3
* Google Cloud Platform (GCP)

---

# 🚀 Step-by-Step Setup

## 1️⃣ Install Docker on Host VM

```bash
apt update
apt install docker.io -y
systemctl enable docker
systemctl start docker
```

---

## 2️⃣ Create Docker Containers

```bash
docker run -dit --name ansible-master ubuntu:24.04 bash
docker run -dit --name target1 ubuntu:24.04 bash
docker run -dit --name target2 ubuntu:24.04 bash
```

---

# ⚙️ Configure Ansible Master

## Access Container

```bash
docker exec -it ansible-master bash
```

## Install Required Packages

```bash
apt update
apt install software-properties-common vim iputils-ping openssh-client python3 -y
```

## Install Ansible

```bash
add-apt-repository --yes --update ppa:ansible/ansible
apt install ansible -y
```

## Create Ansible Configuration

```bash
mkdir -p /etc/ansible
touch /etc/ansible/ansible.cfg
```

---

# 🔐 Configure Target Nodes

Repeat these steps for both `target1` and `target2`.

## Access Target Container

```bash
docker exec -it target1 bash
```

## Install SSH & Python

```bash
apt update
apt install openssh-server python3 -y
```

## Configure SSH

Edit SSH config file:

```bash
vi /etc/ssh/sshd_config
```

Update/Add:

```text
PermitRootLogin yes
PasswordAuthentication yes
```

## Set Root Password

```bash
passwd
```

Example password:

```text
admin
```

## Start SSH Service

```bash
service ssh start
```

---

# 🌐 Get Container IP Addresses

Run on Host VM:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' target1
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' target2
```

---

# 📋 Configure Inventory File

Inside `ansible-master`:

```bash
vi /etc/ansible/hosts
```

Example:

```ini
[servers]
172.17.0.3
172.17.0.4
```

---

# 🔑 Configure Passwordless SSH

Generate SSH Key:

```bash
ssh-keygen
```

Copy Key to Targets:

```bash
ssh-copy-id root@172.17.0.3
ssh-copy-id root@172.17.0.4
```

---

# ✅ Verify Connectivity

```bash
ansible all -m ping
```

Expected Output:

```text
172.17.0.3 | SUCCESS
172.17.0.4 | SUCCESS
```

---

# 📄 Create Ansible Playbook

```bash
vi installnginx.yaml
```

Add:

```yaml
---
- hosts: all
  become: yes

  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: yes
```

---

# ▶️ Run Playbook

```bash
ansible-playbook installnginx.yaml
```

---

# 🎯 Learning Outcomes

* Ansible Configuration Management
* Docker Container Networking
* SSH Automation
* Inventory Management
* Infrastructure as Code (IaC)
* Multi-node Orchestration
* Playbook Automation

---

# 📌 Advantages of This Lab

✅ Lightweight setup
✅ No multiple VMs required
✅ Fast provisioning
✅ Beginner-friendly
✅ Cost-effective cloud lab
✅ Real-world automation practice

---

# 📚 Future Improvements

* Add Docker Compose
* Configure Ansible Roles
* Use Dynamic Inventory
* Integrate Jenkins CI/CD
* Deploy Kubernetes Cluster
* Add Monitoring with Prometheus & Grafana

---

# 👨‍💻 Author

Sudhir Gore
Cloud & Linux Operations Engineer
