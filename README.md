# Network Block Device (NBD) Storage Architecture

A complete, step-by-step guide to deploying and configuring a **Network Block Device (NBD)** storage architecture using Vagrant and VirtualBox. This project demonstrates how to provision block-level storage over a network, formatted and mounted on a client machine.

---

## 🏗️ Architecture Overview

The infrastructure consists of two virtualized nodes provisioned via Vagrant:

* **`nbd_server`** (`192.168.56.10`): Acts as the storage backend, hosting raw block storage allocations and exporting them over the TCP/IP network.
* **`nbd_client`**: The consumer node that connects to the remote server, attaches the raw network device locally (`/dev/nbd0`), formats it, and mounts it into the local user space.

---

## 📋 Prerequisites

Before starting, ensure you have the following installed on your host machine:
* [Vagrant](https://www.vagrantup.com/)
* [Oracle VM VirtualBox](https://www.virtualbox.org/)
* Linux/Unix Terminal

---

## 🚀 Deployment Guide

### Step 1: Provision the Infrastructure
Clone the repository, navigate to the project directory, and spin up the Vagrant nodes:
```bash
git clone [https://github.com/wafiur06/NBD_Setup.git](https://github.com/wafiur06/NBD_Setup.git)
cd NBD_Setup
vagrant up
```

### Step 2: NBD Server Configuration (nbd_server)

SSH into the server node:
```bash

vagrant ssh nbd_server
```

Install dependencies, allocate a 1GB raw disk image, and configure the NBD exporter:
```bash

# Install NBD Server
sudo apt update && sudo apt install nbd-server -y

# Allocate a 1GB dummy raw block storage file
sudo dd if=/dev/zero of=/var/nbd-disk.img bs=1M count=1024
sudo chmod 777 /var/nbd-disk.img

# Configure the export interface
echo -e "[export1]\nexportname = /var/nbd-disk.img" | sudo tee -a /etc/nbd-server/config

# Restart the daemon to apply changes
sudo systemctl restart nbd-server
```
### Step 3: NBD Client Configuration (nbd_client)

Open a new terminal tab and SSH into the client node:
```bash

vagrant ssh nbd_client
```
Install the client package, load the kernel module, and map the remote block storage:
```bash

# Install NBD Client and load the kernel module
sudo apt update && sudo apt install nbd-client -y
sudo modprobe nbd

# Connect to the remote storage server
sudo nbd-client 192.168.56.10 -N export1 /dev/nbd0

# Format the attached block device to ext4
sudo mkfs.ext4 /dev/nbd0

# Create a mount point and mount the drive
sudo mkdir -p /mnt/nbd_drive
sudo mount /dev/nbd0 /mnt/nbd_drive
```
## 📊 Verification & Status

To verify the health and status of your active NBD connection, run the following commands on the client machine:

### 1. Verify Mount Status:
```bash

df -h | grep nbd
```
Expected Output: /dev/nbd0 should be mounted on /mnt/nbd_drive with 1.0G capacity.

### 2. Inspect Network Topology (TCP Socket 10809):
```bash

sudo ss -antp | grep 10809
```
Expected Output: Shows an ESTAB (Established) connection to 192.168.56.10:10809.
🛑 Clean Up (Teardown)

To safely unmount the drive and power down the virtual machines:
```bash

# Inside the client node:
sudo umount /mnt/nbd_drive
sudo nbd-client -d /dev/nbd0
exit

# On the host machine:
vagrant halt
```
