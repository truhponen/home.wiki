# Modem setting (ZTE MC801A)

e.g. After reset

1. Go to http://192.168.100.1
2. Set
    1. Nykyinen tila: "Siltaava tila"
4. Go to "...\Wi-Fi asetukset\
5. Set
    1. WLAN-kytkin: "Pois käytöstä"
7. Go to "...\5G asetukset\Yhteyspiste"
8. Set
   1. PDP-tyyppi: "IPv4"
   2. Yhteyspiste: "internet4" (default: "internet")
9. Go to "...\Lisäasetukset\Reititin"
10. Set
    1. DHCP-palvelin: "Ei käytössä"

# Router settings (Deco)
1. Management page: app
4. Go to "\Lisää\Lisäasetukset\NAT-siirto\Portin edelleenlähetys"
5. Add port forwarding for ports
   1. 80
   2. 443
   3. 943
   4. 945
   5. 1194

# NGINX 

    http {
        server {
            listen 80;
            listen [::]:80;
        
            server_name xxxxxx;
            server_tokens off;
        
            location / {
                return 301 https://$host$request_uri;
            }
        }


# Open VPN Access server

If Raspberry Pi, OS has to be Ubuntu 20.04 LTS.

Instructions: https://openvpn.net/vpn-server-resources/install-openvpn-access-server-on-raspberry-pi/

Status of Access Server

    sudo systemctl status openvpnas

Update host's privkey to OpenVPS

    sudo /usr/local/openvpn_as/scripts/sacli --key "cs.priv_key" --value_file "/etc/letsencrypt/live/truhponen.duckdns.org/privkey.pem" ConfigPut

Update host's fullchain to OpenVPS

    sudo /usr/local/openvpn_as/scripts/sacli --key "cs.cert" --value_file "/etc/letsencrypt/live/truhponen.duckdns.org/fullchain.pem" ConfigPut

Restart Access Server

    sudo /usr/local/openvpn_as/scripts/sacli start

OR
    
    sudo systemctl restart openvpnas

#### Restart on failure

Instructions based on: https://www.digitalocean.com/community/tutorials/how-to-configure-a-linux-service-to-start-automatically-after-a-crash-or-reboot-part-2-reference

    sudo nano /etc/systemd/system/multi-user.target.wants/openvpnas.service

set in "Service"-section

    Restart=on-failure

To test setup find main PID

    sudo systemctl status openvpnas.service

Kill main process

    sudo kill -9 [add PID number here]

Check if process comes back alive

    sudo systemctl status openvpnas.service
