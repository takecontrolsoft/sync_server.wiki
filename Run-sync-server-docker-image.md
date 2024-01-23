<img src="https://takecontrolsoft.eu/wp-content/uploads/2023/11/TakeControlTransparentGreenLogo-1.png" alt="Sync Device by Take Control - software & infrastructure" width="25%">

[![Web site](https://img.shields.io/badge/Web_site-takecontrolsoft.eu-pink)](https://takecontrolsoft.eu/)
[![Discord](https://img.shields.io/badge/Discord-Chat-lightgrey?style=flat&logo=discord)](https://discord.gg/GyxGznbC)
[![Linked in](https://img.shields.io/badge/Linked_In-takecontrolsoft-blue?style=flat&logo=linkedin)](https://www.linkedin.com/company/take-control-si/)
[![Docker Hub](https://img.shields.io/badge/Docker_Hub-takecontrolorg-blue?style=flat&logo=docker)](https://hub.docker.com/repository/docker/takecontrolorg/sync_server/general)

**DockerHub:** 

![Docker Image Size (tag)](https://img.shields.io/docker/image-size/takecontrolorg/sync_server/latest)
![Docker Pulls](https://img.shields.io/docker/pulls/takecontrolorg/sync_server)

Open docker hub repository [takecontrolorg](https://hub.docker.com/repository/docker/takecontrolorg/sync_server)
* Pull the docker image: 

> `docker pull takecontrolorg/sync_server:latest`

> `docker run -p 3000:3000 --env "LOG_LEVEL=3" takecontrolorg/sync_server:latest` 

where log levels can be as follow: https://pkg.go.dev/github.com/takecontrolsoft/go_multi_log/logger/levels#LogLevel

***

_To install docker on an ubuntu22.04 machine use:_

_* install_

_> `sudo apt install docker.io`_

_* enable on boot_

_> `sudo systemctl enable --now docker`_

_* give permissions_

_> `sudo chmod 666 /var/run/docker.sock`_
***

