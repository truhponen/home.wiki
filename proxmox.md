# Setting up Proxmox node for Kotimme-datacenter 

1. Create node with ZFS-file system

2. Create udev rule that make USB devices exposable to containers (modify uid and gid)

   Create udev rule-file

       nano /etc/udev/rules.d/usb-ITead_Sonoff_Zigbee.rules

   Add row

       SUBSYSTEM=="tty", ATTRS{removable}=="removable", OWNER="100000", GROUP="100000"

   * "tty" refers to USB
   * "removable" distinguish removable devices

   Reload udev rules

       udevadm control --reload

   Unplug and plug USB device or retrigger rule

       udevadm trigger

   Check owner of file...

       ls -al /dev/ttyUSB0

   Result is something like ...

   `crw-rw---- 1 100000 100000 188, 0 Nov  7 18:18 /dev/ttyUSB0`


3. Mount Lacie Cloud box in fstab. This has to be done on OS level as SMB version 1 is not supported by Proxmox

        //192.168.68.142/Family /mnt/lacie-cloudbox cifs vers=1.0,username=[username],password=[password],file_mode=0755,dir_mode=0755,uid=100000,gid=100000  0  0

4. Mount Config shares in fstab because Proxmox doesn't allow control of uid and gid values

        //192.168.68.101/config /mnt/config/101 cifs username=[username],password=[password],file_mode=0755,dir_mode=0755,uid=100000,gid=100000  0  0
        //192.168.68.103/config /mnt/config/103 cifs username=[username],password=[password],file_mode=0755,dir_mode=0755,uid=100000,gid=100000  0  0
        //192.168.68.104/config /mnt/config/104 cifs username=[username],password=[password],file_mode=0755,dir_mode=0755,uid=100000,gid=100000  0  0
        //192.168.68.105/config /mnt/config/105 cifs username=[username],password=[password],file_mode=0755,dir_mode=0755,uid=100000,gid=100000  0  0
        //192.168.68.106/config /mnt/config/106 cifs username=[username],password=[password],file_mode=0755,dir_mode=0755,uid=100000,gid=100000  0  0
        //192.168.68.107/config /mnt/config/107 cifs username=[username],password=[password],file_mode=0755,dir_mode=0755,uid=100000,gid=100000  0  0

# Mount folder to LXC

    pct set [ID] -mp0 /mnt/config,mp=/config-shared

# Enable SSH (with password) to container

1. Go to host

2. Attach container to host

       lxc-attach --name <ID>

3. Edit SSH-config in container

       nano /etc/ssh/sshd_config

4. Change ...

    `PermitRootLogin without-password`

    to

    `PermitRootLogin yes`

5. Save and restart ssh service

    service ssh restart

# How to remove “You do not have a valid subscription for this server”

Instructions copied from Roaster-Dude https://www.reddit.com/r/Proxmox/comments/tgojp1/removing_proxmox_subscription_notice/?share_id=S5V91w5M7jBQ7jAn2bnwn&utm_content=2&utm_medium=android_app&utm_name=androidcss&utm_source=share&utm_term=14

Similar instruction are available also in https://dannyda.com/2020/05/17/how-to-remove-you-do-not-have-a-valid-subscription-for-this-server-from-proxmox-virtual-environment-6-1-2-proxmox-ve-6-1-2-pve-6-1-2/

## Steps

1. Login to proxmox server.
2. Change folder 

        cd /usr/share/javascript/proxmox-widget-toolkit

3. Backup file 

        cp proxmoxlib.js proxmoxlib.js.bak

4. Edit file  

        nano proxmoxlib.js

5. Change `.data.status.toLowerCase() !== 'active')` to `.data.status.toLowerCase() == 'active')`
5. Save file
6. Restart Proxmox e.g.  

        systemctl restart pveproxy.service

