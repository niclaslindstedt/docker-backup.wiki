## Use case

You have a Docker volume that you want to backup, but you can't/won't add the docker-backup image to that compose file.

## Solution

Create a new `docker-compose.yml` file and reference the volume using `external: true`.

```
version: '3'

services:
  backup:
    image: niclaslindstedt/docker-backup:latest
    volumes:
      - nginx-config:/volumes/nginx-config

volumes:
  nginx-config:
    external: true
```

The backup container will then create backups of the `nginx-volume` according to the [[ cron schedule | Scheduling Backups ]].