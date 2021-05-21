### Index

* [[ General | Environment-variables#general ]]
  * [[ ARCHIVE_TYPE | Environment-variables#archive_type ]]
  * [[ MINIMUM_FREE_SPACE | Environment-variables#minimum_free_space ]]
  * [[ TZ | Environment-variables#tz ]]
  * [[ ASSUME_YES | Environment-variables#assume_yes ]]
* [[ Scheduling | Environment-variables#scheduling ]]
  * [[ CRON_BACKUP | Environment-variables#cron_backup ]]
  * [[ CRON_LTS | Environment-variables#cron_lts ]]
  * [[ CRON_PRUNE | Environment-variables#cron_prune ]]
* [[ Backup pruning | Environment-variables#backup-pruning ]]
  * [[ ENABLE_LTS | Environment-variables#enable_lts ]]
  * [[ ENABLE_PRUNE | Environment-variables#enable_prune ]]
  * [[ KEEP_BACKUPS_FOR_DAYS | Environment-variables#keep_backups_for_days ]]
  * [[ KEEP_DAILY_AFTER_HOURS | Environment-variables#keep_daily_after_hours ]]
  * [[ KEEP_WEEKLY_AFTER_DAYS | Environment-variables#keep_weekly_after_days ]]
  * [[ KEEP_MONTHLY_AFTER_WEEKS | Environment-variables#keep_monthly_after_weeks ]]
  * [[ KEEP_LTS_FOR_MONTHS | Environment-variables#keep_lts_for_months ]]
* [[ Backup encryption | Environment-variables#backup-encryption ]]
  * [[ ENCRYPT_ARCHIVES | Environment-variables#encrypt_archives ]]
  * [[ ENCRYPTION_PASSPHRASE | Environment-variables#encryption_passphrase ]]
  * [[ ENCRYPTION_ALGORITHM | Environment-variables#encryption_algorithm ]]
* [[ Backup integrity | Environment-variables#backup-integrity ]]
  * [[ CREATE_CHECKSUMS | Environment-variables#create_checksums ]]
  * [[ VERIFY_CHECKSUMS | Environment-variables#verify_checksums ]]
  * [[ CREATE_SIGNATURES | Environment-variables#create_signatures ]]
  * [[ VERIFY_SIGNATURES | Environment-variables#verify_signatures ]]
  * [[ SIGNING_KEY | Environment-variables#signing_key ]]
  * [[ SIGNING_PASSPHRASE | Environment-variables#signing_passphrase ]]
  * [[ GENERATE_GPG_KEY | Environment-variables#generate_gpg_key ]]
  * [[ GPG_KEY_LENGTH | Environment-variables#gpg_key_length ]]
  * [[ GPG_KEY_NAME | Environment-variables#gpg_key_name ]]
  * [[ GPG_KEY_EMAIL | Environment-variables#gpg_key_email ]]
* [[ Container management | Environment-variables#container-management ]]
  * [[ PROJECT_NAME | Environment-variables#project_name ]]
  * [[ PAUSE_CONTAINERS | Environment-variables#pause_containers ]]
* [[ Verbosity | Environment-variables#verbosity ]]
  * [[ LOG_LEVEL | Environment-variables#log_level ]]
  * [[ DEBUG | Environment-variables#debug ]]

***

# Introduction

Settings in `docker-backup` are changed using environment variables.

To change an environment variable, simply assign it a new value in the `environment:` section of your `docker-compose.yml`.

Example of how to set the `CREATE_CHECKSUMS` environment variable to `false`:

```
version: "3.7"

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

# General

## `ARCHIVE_TYPE`

Default: `tgz`

The type of archive you want your backups to be stored using. If you need to keep permissions on your backups intact, use the `tgz` archive type, which is the default one. If you have a lot of similar files, you should use the `7z` archive type, since it is very good at compressing similar files.

Should be one of the following: `tgz` `zip` `rar` `7z`

## `MINIMUM_FREE_SPACE`

Default: `30`

The amount of gigabytes that the backup script should respect before creating a new backup.

The `backup` script will estimate how much disk space the backup will require, and check whether the `/backup` directory can handle the backup without exceeding this limit. If the backup cannot be created without exceeding the limit, it will remove the oldest backup in the `/backup` directory to make space for the new backup.

## `TZ`

Default: `UTC`

The timezone used for setting timestamps on the backups.

See [Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for a comprehensive list of timezones (*TZ database name*).

## `ASSUME_YES`

Default: `false`

Set to `true` if you don't want the scripts to ask for your confirmation, e.g. when restoring a backup.

Useful for automation, e.g. if you want to restore something through a script and don't want to interact with the restore script.

# Scheduling

## `CRON_BACKUP`

Default: `0 5 * * *` (at 5:00 am every day)

The cron schedule that triggers the `backup` script, which will create backups of *all* folders inside the `/volumes` directory.

## `CRON_LTS`

Default: `0 9 * * *` (at 9:00 am every day)

The cron schedule that triggers the `store` script, which will copy the *latest* backup of each folder in the `/volumes` directory to the `/lts` directory for long-term storage.

## `CRON_PRUNE`

Default: `0 3 * * *` (at 3:00 am every day)

The cron schedule that triggers the `prune` script, which will purge old backups (as determined by `KEEP_BACKUPS_FOR_DAYS`) and prune backups from the long-term storage, configured using the environment variables below.

# Backup pruning

To efficiently use your disk space, you might want to prune your older backups so that you don't keep one backup per hour for backups that are years old.

Use the environment variables below to tweak backup pruning to fit your needs.

## `ENABLE_LTS`

Default: `true`

Enables the long-term storage functionality. If this is disabled (by setting it to any value other than `true`), no backups will be copied to the `/lts` folder, and thus they will only be kept as long as the `KEEP_BACKUPS_FOR_DAYS` variable dictates.

## `ENABLE_PRUNE`

Default: `true`

Enables pruning of old backups. If this is disabled (by setting it to any value other than `true`), no backups will ever be removed by the prune script.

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

# Backup encryption

If you're storing your backups on systems that you do not trust, you should definitely encrypt your backups.

## `ENCRYPT_ARCHIVES`

Default: `false`

Set this to `true` if you want to have your backups encrypted after being compressed. If you want to restore your backups, you should use the `restore` script, and _do not change the filename of your backup_ or the system might not automatically understand that your backup was encrypted during backup.

An encrypted backup will have an `.enc` file extension.

## `ENCRYPTION_PASSPHRASE`

If you're using encryption (above), you need to set a passphrase. Keep in mind that this passphrase will currently be stored in clear text on your backup host. Encrypting backups is currently mainly a way of protecting them if you keep them stored in a different location (e.g. long-term storage in S3).

This variable needs to be at least 30 characters long if used. Turn this check off by setting `SKIP_PASSPHRASE_LENGTH_CHECK` to `false`.

## `ENCRYPTION_ALGORITHM`

Default: `AES256`

The encryption algorithm used to encrypt files.

Should be one of the following: `IDEA` `CAST5` `BLOWFISH` `AES256` `TWOFISH` `CAMELLIA256`

# Backup integrity

To make sure your backups have intact integrity, you should enable the creation and verification of checksums.

## `CREATE_CHECKSUMS`

Default: `true`

Enables the creation of checksums (`.sfv` files) during backup. Will create an `.sfv` file for both your backup and your encrypted backup (if you use encrypted backups), and verify them both when restoring them.

## `VERIFY_CHECKSUMS`

Default: `true`

Enables the verification of checksums (when available). If a checksum is not valid, the backup will not be restored (to prevent it messing up your data). This is to ensure that the files haven't been damaged during transmission.

## `CREATE_SIGNATURES`

Default: `false`

Enables the creation of signatures (`.sig` files) during backup. Will create a `.sig` file for each of the `.sfv` checksum file that is generated.

## `VERIFY_SIGNATURES`

Default: `false`

Enables the verification of signatures (when available). If a signature is not valid, the backup will not be restored, since the checksum file has likely been tampered with (and thus also your backup file).

## `SIGNING_KEY`

default: `signing_key.asc`

The name of the signing key to use (or generate).

This is either your own GPG key passphrase, or the one that is used to generate a new GPG key for signatures.

## `SIGNING_PASSPHRASE`

The passphrase used to create signatures.

This is either your own GPG key passphrase, or the one that is used to generate a new GPG key for signatures.

## `GENERATE_GPG_KEY`

default: `false`

Whether to generate a gpg key if none is provided or not.

## `GPG_KEY_LENGTH`

default: `2048`

The length of the GPG key (DSA). Either `2048` or `4096`. Only applicable when you do not provide your own GPG key.

## `GPG_KEY_NAME`

default: `docker-backup`

The name used for generating a GPG key for signatures. Only applicable when you do not provide your own GPG key.

## `GPG_KEY_EMAIL`

default: `docker.backup@example.com`

The e-mail used for generating a GPG key for signatures. Only applicable when you do not provide your own GPG key.

# Container management

If you're running a database or similar, you might want the backup script to stop the database container before performing a backup.

This functionality is only supported by the `-docker` tagged images (e.g. `latest-docker`).

## `PROJECT_NAME`

This variable is used to help the `backup` script understand what the Docker containers running is named.

If the folder containing your `docker-compose.yml` file is named `my_project`, you should set the `PROJECT_NAME` variable to `my_project`.

It will then assume that all containers running in this project are called `my_project_<service_name>_1`.

## `PAUSE_CONTAINERS`

A list of container names (comma-separated) that should be paused during backup.

If this is set to e.g. `mysql, game-engine` it will pause containers `mysql` and `game-engine` before making a backup.

# Verbosity

The following variables adjust the amount of information that is sent to the standard output.

## `LOG_LEVEL`

Default: `2`

Set to a value between `0` and `5`, `0` gives you the bare essentials and `5` is the most verbose. If you want to understand more of what is happening during the backup process, try increasing this number.

## `DEBUG`

Default: `false`

Set to `true` to enable debug logging. This will only be useful if you are a developer. Otherwise it will just be cluttering your output with garbage.