# Docker

- Docker image: `davenchy/live-torrent-backend`

- Container's exported port: 3000

## RUN

```
docker run --name live-torrent-backend -p 3000:3000 -e "OSUA=<opensubtitles user agent>" davenchy/live-torrent-backend
```

## Build from source

- Create a new image

`docker build <image name> .`

- Create a new container

`docker container create --name <container name> -p <port>:3000  -e "OSUA=<opensubtitles user agent>" <image name>`

- Start/Stop the container

`docker start <container name>`

`docker stop <container name>`