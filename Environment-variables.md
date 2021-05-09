Here is a list of the available environment variables that lets you modify the behaviour of `docker-backup`.

Variable | Default | Description
--- | --- | ---
`ENABLE_LTS` | `true` | Set to 'false' to disable long-term storage.
`ENABLE_PRUNE` | `true` | Set to 'false' to disable purging of old backups.
`CRON_BACKUP` | `0 5 * * *` | Cron schedule for creating backups of all volumes.
`CRON_LTS` | `0 9 * * *` | Cron schedule for copying backups to the long-term storage folder.
`CRON_PRUNE` | `0 3 * * *` | Cron schedule for pruning backups.
`VERBOSE` | `false` | Set to 'true' to enable extra verbose logging.
`DEBUG` | `false` | Set to 'true' to enable debug logging.
`ASSUME_YES` | `false` | Set to 'true' to always assume yes when asking for confirmation.
`ARCHIVE_TYPE` | `tgz` | Use this archive type for storage, one of: `tgz` `zip` `rar` `7z`
`ENCRYPT_ARCHIVES` | `false` | Encrypt archives using AES-256 CBC.
`ENCRYPTION_PASSWORD` | | Set a password to encrypt (and decrypt) files with.
`KEEP_BACKUPS_FOR_DAYS` | `30` | Set to how many days you want to keep backups in the short-term backup folder.
`KEEP_LTS_FOR_MONTHS` | `6` | Set to how long you want to keep long-term storage backups.
`KEEP_DAILY_AFTER_HOURS` | `24` | The breakpoint (in hours) for when hourly backups turn into daily.
`KEEP_WEEKLY_AFTER_DAYS` | `14` | The breakpoint (in days) for when daily backups turn into weekly.
`KEEP_MONTHLY_AFTER_WEEKS` | `4` | The breakpoint (in weeks) for when weekly backups turn into monthly.
`MINIMUM_FREE_SPACE` | `30` | Set to how many gigabytes of storage you want to keep free.
`CREATE_CHECKSUMS` | `true` | Set to 'false' to disable creation of checksums (sfv).
`VERIFY_CHECKSUMS` | `true` | Set to 'false' to disable checksum (sfv) verification before restoring a backup and after copying a backup to long-term storage.
`PROJECT_NAME` | | The name of the project folder (used for naming containers with docker-compose).
`PAUSE_CONTAINERS` | | The names of the containers that should be stopped before backing up & restoring. Comma-separated list.

## Changing an environment variable

To change an environment variable, simply assign it a new value in the `environment:` section of your `docker-compose.yml`.

Example of how to set the `CREATE_CHECKSUMS` environment variable to `false`:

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
      - CREATE_CHECKSUMS=false
```