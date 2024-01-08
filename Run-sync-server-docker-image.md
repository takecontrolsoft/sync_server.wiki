<img src="https://takecontrolsoft.eu/wp-content/uploads/2023/11/TakeControlTransparentGreenLogo-1.png" alt="Sync Device by Take Control - software & infrastructure" width="25%">

[![Web site](https://img.shields.io/badge/Web_site-takecontrolsoft.eu-pink)](https://takecontrolsoft.eu/)
[![Linked in](https://img.shields.io/badge/Linked_In-page-blue)](https://www.linkedin.com/company/take-control-si/)
[![Docker Hub](https://img.shields.io/badge/Docker_Hub-repo-blue)](https://hub.docker.com/repository/docker/takecontrolorg/sync_server/general)

**DockerHub:** 

![Docker Image Size (tag)](https://img.shields.io/docker/image-size/takecontrolorg/sync_server/latest)
![Docker Pulls](https://img.shields.io/docker/pulls/takecontrolorg/sync_server)

Open docker hub repository [takecontrolorg](https://hub.docker.com/repository/docker/takecontrolorg/sync_server)
* Pull the docker image: 

> `docker push takecontrolorg/sync_server:latest`

To install docker on an ubuntu22.04 machine use:
* install

> `sudo apt install docker.io`

* enable on boot

> `sudo systemctl enable --now docker`

* give permissions

> `sudo chmod 666 /var/run/docker.sock`

Then you can pull the image:
> `docker push takecontrolorg/sync_server:latest`
