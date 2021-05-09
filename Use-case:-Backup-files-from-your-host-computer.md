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
```

The backup container will then create backups of the `/home/niclas/Documents` folder according to the [[ cron schedule | Scheduling Backups ]].