To efficiently use your disk space, you might want to prune your older backups so that you don't keep one backup per hour for backups that are years old.

Use the environment variables below to tweak backup pruning to fit your needs.

## `ENABLE_LTS`

Default: `true`

Enables the long-term storage functionality. If this is disabled (by setting it to any value other than `true`), no backups will be copied to the `/lts` folder, and thus they will only be kept as long as the `KEEP_BACKUPS_FOR_DAYS` variable dictates.

## `ENABLE_PRUNE`

Default: `true`

Enables pruning of old backups. If this is disabled (by setting it to any value other than `true`), no backups will ever be removed by the prune script.

## `CRON_LTS`

Default: `0 9 * * *` (at 9:00 am every day)

The cron schedule that triggers the `store` script, which will copy the *latest* backup of each folder in the `/volumes` directory to the `/lts` directory for long-term storage.

## `CRON_PRUNE`

Default: `0 3 * * *` (at 3:00 am every day)

The cron schedule that triggers the `prune` script, which will purge old backups (as determined by `KEEP_BACKUPS_FOR_DAYS`) and prune backups from the long-term storage, configured using the environment variables below.

## `KEEP_BACKUPS_FOR_DAYS`

Default: `30`

Determines for how many days you wish to keep backups in the `/backup` directory. Since the backup cron schedule can be set to any interval, this directory can become large quite quickly.

If this is set to e.g. `30`, the prune script will remove any backups in the `/backup` folder that is older than 30 days. If you take backups often and/or your backups are large in size, you might want to reduce this number to save disk space.

## `KEEP_DAILY_AFTER_HOURS`

Default: `24`

Once a backup is this old (in hours), the prune script will start removing all backups except for the *first* backup of the day.

If this is set to `24`, any backups copied to `/lts` (as determined by the `CRON_LTS` variable) will be kept for a minimum of **24 hours**.

## `KEEP_WEEKLY_AFTER_DAYS`

Default: `14`

Once a backup is this old (in days), the prune script will start removing all backups except for the *first* backup of the week.

**Note:** The script counts *Monday* as the first day of the week.

## `KEEP_MONTHLY_AFTER_WEEKS`

Default: `4`

Once a backup is this old (in weeks), the prune script will start removing all backups except for the *first* backup of the month.

## `KEEP_LTS_FOR_MONTHS`

Default: `6`

The amount of months to keep long-term backups.

If this is set to e.g. `12`, the long-term backups in `/lts` will be kept for a maximum of 12 months, and then they will be deleted.
