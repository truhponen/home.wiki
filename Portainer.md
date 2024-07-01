# Installation / update
Portainer documentation https://docs.portainer.io/start/install-ce/server/docker/linux#deployment

1. Stop current Portainer

        docker stop portainer

2. Remove current Portainer 

        docker rm portainer

3. Pull latest image

        docker pull portainer/portainer-ce:latest

1. Run Portainer. Command maps certificates from mounted directory to Portainer default files

        docker run -d -p 8000:8000 -p 9000:9000 -p 9443:9443 \
        --name portainer --restart=always --network=home-automation_home-automation \
        -v /config/cert/certificate.pem:/certs/portainer.crt -v /config/cert/key.pem:/certs/portainer.key \
        -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest

# Common issues

Bad Gateway from Cloudflare to Portainer is due to fact that Portainer container is not in same network with Cloudflared.