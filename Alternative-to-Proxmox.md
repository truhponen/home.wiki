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

# Install Debian "root on ZFS"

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