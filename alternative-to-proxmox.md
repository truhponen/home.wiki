---
title: alternative-to-proxmox
description: 
published: true
date: 2024-12-18T15:35:29.327Z
tags: 
editor: markdown
dateCreated: 2024-12-18T15:24:57.318Z
---

It might be silly to run Kubernetes on LXC but I like how LXCs organize each server. 

Plan outline

1. Boot with Debian live image
2. Install Debian "root on ZFS"
3. Install Incus
4. Instal K8s in LXC


## Boot with Debian live image

Download iso

    wget -b https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/debian-live-12.6.0-amd64-standard.iso

Check USB

    fdisk -l

Check mounts

    mount -l

Unmount USB

    umount /media/...

Copy iso to USB

    dd if=debian-live-12.4.0-amd64-standard.iso of=/dev/sdX bs=1M status=progress oflag=sync

## Install Debian "root on ZFS"

https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/Debian%20Bookworm%20Root%20on%20ZFS.html

Get sudo

    sudo -i


UEFI for DISK1

    sgdisk     -n2:1M:+512M   -t2:EF00 $DISK1

Boot pool to disk 1

    sgdisk     -n3:0:+1G      -t3:BF01 $DISK1

Unencrypted pool to DISK1

    sgdisk     -n4:0:0        -t4:BF00 $DISK1

Unencrypted pool to DISK2

    zpool create \
    -o ashift=12 \
    -o autotrim=on \
    -o compatibility=grub2 \
    -o cachefile=/etc/zfs/zpool.cache \
    -O devices=off \
    -O acltype=posixacl -O xattr=sa \
    -O compression=lz4 \
    -O normalization=formD \
    -O relatime=on \
    -O canmount=off -O mountpoint=/boot -R /mnt \
    bpool mirror \
    /dev/disk/by-id/nvme-eui.002538b371b4cbb4-part3 \
    /dev/disk/by-id/ata-ADATA_SU650_2O0429Q9GCPW-part3


## Install Kubernetes

Instance

Config from https://microk8s.io/docs/install-lxd

Additionally Kubernetes requires config file of system ... which I just pushed as is

On host:

    incus file push /boot/config-6.1.0-23-amd64 kube-1/boot/config-6.1.0-23-amd64

Instruction from https://github.com/cri-o/packaging/blob/main/README.md#usage

On instance:

set variables:

    KUBERNETES_VERSION=v1.31
    CRIO_VERSION=v1.30

install basic stuff if not installed

    apt update
    apt install -y software-properties-common curl

add kubernetes repository to apt

    curl -fsSL https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/Release.key |
        gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    
    echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/ /" |
        tee /etc/apt/sources.list.d/kubernetes.list

add cri-o repository to apt

    curl -fsSL https://pkgs.k8s.io/addons:/cri-o:/stable:/$CRIO_VERSION/deb/Release.key |
        gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg
    
    echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] https://pkgs.k8s.io/addons:/cri-o:/stable:/$CRIO_VERSION/deb/ /" |
        tee /etc/apt/sources.list.d/cri-o.list

Install cri-o and kube-stuff

fuse-overlayfs was added based on https://github.com/containers/podman/issues/5721

    apt update
    apt install -y  fuse-overlayfs cri-o kubelet kubeadm kubectl

Start cri-o

    systemctl start crio.service

I haven't bothered to understand these (swap should be off based on container configs, modprobe cannot be performed)

    swapoff -a
    modprobe br_netfilter
    sysctl -w net.ipv4.ip_forward=1

Initialize cluster

    kubeadm init

As I'm lazy and using root... but this doesn't work

    export KUBECONFIG=/etc/kubernetes/admin.conf

I had to copy config correct place

   cp /etc/kubernetes/admin.conf ~/.kube/config

Verify cluster based on these instructions https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

    kubectl cluster-info

Result for me was 

_Kubernetes control plane is running at https://192.168.68.6:6443_

_CoreDNS is running at https://192.168.68.6:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy_

## Install helm

Configure repository

    curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null

    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list

Install 

    apt update
    apt install helm

## Install dashboard

Add repo

    helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/

Install 

    helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --create-namespace --namespace kubernetes-dashboard

Forward port

    kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443

Note! port-forward doesn't return
