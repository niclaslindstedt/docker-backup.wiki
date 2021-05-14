## How do I change the timezone? My backups get the wrong timestamp

Use the [[ TZ | Environment-variables#tz ]] environment variable.

## Can I speed up the archiving of backups?

Backups are first written to `/tmp/backup` before moved to the backup folder. If you have enough memory to store your backups temporarily in memory before moving them to their final destination, you can mount a `tmpfs` in-memory filesystem at `/tmp/backup` to speed things up.

```
version: '3'

services:
  ...
  backup:
    ...
    tmpfs:
      - /tmp/backup:mode=700,uid=1000,gid=1000
```