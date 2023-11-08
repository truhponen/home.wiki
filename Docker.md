# Creating container image using Docker

To Docker hub

    docker buildx build -t truhponen/my-departures:latest --platform linux/arm64 --push .
        
To Git hub

    sudo docker buildx build -t ghcr.io/truhponen/my-departures:latest --platform linux/arm64 --push .


* "Docker buildx build" to create Pi + Linux compliant image on Windows
* "-t ghcr.io/truhponen/" to Git hub **OR** "-t truhponen/" to Docker hub
* "my-departures:latest" to add right tag
* "--platform linux/arm64" to make image Pi + Linux compliant
* "--push" image
* "." actions in project folder

Creating container for PROXMOX

Snippets combined from 
- https://docs.docker.com/engine/install/debian/
- https://docs.portainer.io/start/install-ce/server/docker/linux

1. Create Debian Container

2. Install Docker

        apt-get update
        apt-get install ca-certificates curl gnupg
        install -m 0755 -d /etc/apt/keyrings
        curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
        chmod a+r /etc/apt/keyrings/docker.gpg
        
        echo \
          "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
          "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
          tee /etc/apt/sources.list.d/docker.list > /dev/null
        apt-get update

