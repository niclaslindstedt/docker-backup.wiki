## Use case

You have files on your host computer that you wish to backup.

## Solution

Create a new `docker-compose.yml` file and mount the host folder into the backup container.

```
version: '3'

services:
  backup:
    image: niclaslindstedt/docker-backup:latest
    volumes:
      - /home/niclas/Documents:/volumes/my-documents
      - /mnt/data/backups:/backup
      - /mnt/nas/backups:/lts
```

The backup container will then create backups of the `/home/niclas/Documents` folder according to the [[ cron schedule | Environment-variables#scheduling ]] and place them in the `/mnt/data/backups` folder. The backups will then be copied (and pruned) for long-term storage to `/mnt/nas/backups`.