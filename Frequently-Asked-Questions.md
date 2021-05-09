## How do I change the timezone? My backups get the wrong time.

Use the `TZ` variable to set your timezone:

```
version: '3'

services:
  backup:
    image: niclaslindstedt/docker-backup:latest
    volumes:
      - nginx-config:/volumes/nginx-config
      - /mnt/data/backups:/backup
      - /mnt/nas/backups:/lts
    environment:
      - TZ: Europe/Stockholm
```