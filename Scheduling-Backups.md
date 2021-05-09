Backups are performed according to the scheduling environment variables:

Variable | Default | Description
--- | --- | ---
`CRON_BACKUP` | `0 5 * * *` | Cron schedule for creating backups of all volumes.
`CRON_LTS` | `0 9 * * *` | Cron schedule for copying backups to the long-term storage folder.
`CRON_PRUNE` | `0 3 * * *` | Cron schedule for pruning backups.

### Cron Format

The crontab string is broken down into `<minute> <hour> <day> <month> <day of week>`. See [Crontab.guru](https://crontab.guru/) for more information and construct your own crontab string.

### Changing the default

Simply add the cron environment variable you wish to change in your docker-compose file:

```
version: '3'

services:
  nginx:
    image: nginx:latest
    volumes:
      - nginx-config:/etc/nginx

  backup:
    image: niclaslindstedt/docker-backup:latest
    environment:
      - CRON_BACKUP: */10 * * * *
    volumes:
      - nginx-config:/volumes/nginx-config
```

This would create backups **every 10 minutes** instead of the default (5:00 am).