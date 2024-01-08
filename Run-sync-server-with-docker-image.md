![Docker Image Size (tag)](https://img.shields.io/docker/image-size/takecontrolorg/sync_server/latest)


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
