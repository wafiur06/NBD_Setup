# Network Block Device (NBD) Lab Setup with Vagrant & VirtualBox

A complete step-by-step guide to deploying and configuring a **Network Block Device (NBD)** storage architecture using Vagrant VMs on Linux. This repository documents the entire process, including advanced kernel-level troubleshooting, host virtualization fixes, and network file system deployment.

---

## 🏗️ Architecture Overview

The lab environment consists of two virtualized nodes managed via Vagrant and provisioned with Oracle VM VirtualBox:

* **`nbd_server`** (`192.168.56.10`): Hosts raw block storage allocations and exports them over the network.
* **`nbd_client`**: Connects to the remote server over TCP/IP, attaches the raw network device locally (`/dev/nbd0`), formats it, and mounts it into the local user space.

---

## 🛠️ Phase 1: Host Machine Troubleshooting & Prerequisites

Before provisioning the nodes, critical host-level CPU virtualization (`AMD-V`) resource locks and kernel configurations must be resolved.

### 1. Fix VirtualBox Kernel Modules & Permissions
Reinstall VirtualBox Dynamic Kernel Module Support (DKMS) and assign your host user to the VirtualBox users group:
```bash
sudo apt update
sudo apt install --reinstall virtualbox virtualbox-dkms virtualbox-ext-pack -y
sudo usermod -aG vboxusers $USER

2. Resolve CPU Virtualization Lock (VERR_SVM_IN_USE)

If Docker, KVM, or Libvirt are running on the host, they will monopolize the AMD-V hardware extensions. Safely stop conflicting daemons and reboot the host machine:
Bash

sudo systemctl stop libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd
sudo systemctl stop docker docker.socket
sudo reboot

3. Spin Up the Vagrant Nodes

Once your host machine reboots, open your terminal, navigate to the project directory, and provision the lab:
Bash

cd ~/nbd-lab
vagrant up

🖥️ Phase 2: NBD Server Configuration (nbd_server)

Open a terminal tab, SSH into the server instance via vagrant ssh nbd_server, and execute the following configuration pipeline:
1. Install Server Dependencies & Allocate Storage
Bash

sudo apt update && sudo apt install nbd-server -y

# Allocate a 1GB dummy raw block storage file image
sudo dd if=/dev/zero of=/var/nbd-disk.img bs=1M count=1024

# Set permissive read/write boundaries to allow client format operations
sudo chmod 777 /var/nbd-disk.img

2. Expose the Export Interface

Append the following storage share export metrics into the system configuration file:
Bash

sudo nano /etc/nbd-server/config

Add these configuration arguments at the very bottom of the file:
Ini, TOML

[export1]
exportname = /var/nbd-disk.img

(Save and exit via Ctrl+O ➔ Enter ➔ Ctrl+X)
3. Initialize the Exporter Daemon
Bash

sudo systemctl restart nbd-server

# Verify the network interface assigned to the host-only adapter
hostname -I

Note: In this deployment, the verified private interface IP is 192.168.56.10.
🖥️ Phase 3: NBD Client Configuration (nbd_client)

Open a separate terminal window/tab, SSH into your client via vagrant ssh nbd_client, and consume the exposed network block drive:
1. Install Client Packages & Load Kernel Module
Bash

sudo apt update && sudo apt install nbd-client -y

# Inject the network block device module into the running Linux kernel
sudo modprobe nbd

2. Map and Bind Remote Block Storage

Connect the client machine to the server over the explicit network socket mapping:
Bash

sudo nbd-client 192.168.56.10 -N export1 /dev/nbd0

3. Initialize File System Architecture & Mount Drive

Once attached, treat the mapped network block interface exactly like a local hardware disk drive:
Bash

# Format the attached storage block to standard ext4
sudo mkfs.ext4 /dev/nbd0

# Establish a directory mount target point inside user space
sudo mkdir -p /mnt/nbd_drive

# Mount the operational network drive
sudo mount /dev/nbd0 /mnt/nbd_drive

📊 Phase 4: Verification & Status Inspections

You can inspect and confirm the health metrics of your live infrastructure using these terminal pipelines on the client:
1. Verify Active Partition Mount Capacities
Bash

df -h | grep nbd

Expected Output: Displays /dev/nbd0 provisioned with 1.0G capacity assigned smoothly onto /mnt/nbd_drive.
2. Inspect Netstat Sockets & Topology Matrix

Verify that active raw data packets are passing successfully over TCP socket 10809:
Bash

sudo ss -antp | grep 10809

Expected Output: Shows an active socket state marked as ESTAB (Established) pointing from your client to 192.168.56.10:10809.
🛑 Lab Teardown & Safe Disconnection

To cleanly undo file-system structures, decouple sockets, and power down VMs safely:
Bash

# On the Client Terminal:
sudo umount /mnt/nbd_drive
sudo nbd-client -d /dev/nbd0

# On the Host Machine Project Root:
vagrant halt
