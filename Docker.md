# Docker

- Docker repo: `davenchy/live-torrent-backend`

- Container's exported port: 3000

## RUN

```
docker run --name live-torrent-backend -p 3000:3000 -e "OSUA=<opensubtitles user agent>" davenchy/live-torrent-backend
```