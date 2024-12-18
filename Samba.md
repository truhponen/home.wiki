# Server 

https://wiki.alpinelinux.org/wiki/Setting_up_a_Samba_server

Archive old configuration

    mv /etc/samba/smb.conf /etc/samba/smb.conf.old

create new configuration

    nano /etc/samba/smb.conf

Content of configuration

    [config-shared]
    # to follow symlinks
    follow symlinks = yes
    # to allow symlinks from outside
    wide links = yes
    browseable = yes
    writeable = yes
    force user = root
    force create mode = 0755
    force directory mode = 0755
    path = /config-local

Create user

    adduser samba

Add Samba password

    smbpasswd -a samba

# Client

Based on 
* https://raspberrypi.stackexchange.com/questions/40974/access-network-samba-share-from-pi-client
* https://dev.to/oswllt/proxmox-bind-smb-mount-to-unprivileged-lxc-container-the-easy-way-3l4k

Edit fstab

    nano /etc/fstab


file_mode=0755,dir_mode=0755,uid=1000,gid=1000 

    //192.168.xxx.xxx/share  /path/to/folder cifs credentials=/path/to/.smbcredentials,file_mode=0755,dir_mode=0755,uid=1000,gid=1000  0  0

Test mount

    findmnt --verify

Or

    mount -a

Reload services

    

Mount 

    mount -t cifs -o vers=1.0,username=[username] //192.168.68.142/Family /mnt/lacie-cloudbox