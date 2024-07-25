# Mount folder to LXC

    pct set [ID] -mp0 /mnt/config,mp=/config-shared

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

# Enable SSH (with password) to container

1. Go to host

2. Attach container to host

       lxc-attach --name <ID>

3. Edit SSH-config in container

       nano /etc/ssh/sshd_config

4. Change ...

    `#change the line PermitRootLogin without-password`

    to

    `PermitRootLogin yes`

5. Save and restart ssh service

    service ssh restart

