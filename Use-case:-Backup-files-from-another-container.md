## Use case

You have files inside a Docker container that you would like to backup.

## Solution

You will first need to create a Docker volume and mount it to that container.

In the (stripped-down) example below, we add a volume called `nginx-config` inside `/etc/nginx`.

```
version: '3'

services:
  nginx:
    image: nginx:latest
    volumes:
      - nginx-config:/etc/nginx

  backup:
    image: niclaslindstedt/docker-backup:latest
    volumes:
      - nginx-config:/volumes/nginx-config

volumes:
  nginx-config:
```

The backup container will then create backups of the `nginx-volume` according to the [[ cron schedule | Scheduling Backups ]].