The following commands are available for use inside the backup container:

Command | Description
--- | ---
`backup` | Backup all volumes.
`backup <volume>` | Backup a specific volume (the name of the folder inside `/volumes`).
`store` | Copies the latest backups to the long-term storage location.
`prune` | Purges old backups and prunes long-term backups.
`restore` | Restores all volumes to their latest backups.
`restore <volume>` | Restores the latest backup of the provided volume name.
`restore <backup filename>` | Restores a specific backup to its associated volume.

## Issuing a command

Assuming you named your backup service `backup`, you can type the following to issue a command:

```
docker-compose exec backup <command>
```

If you named your backup container something else, replace `backup` with that name.
