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

