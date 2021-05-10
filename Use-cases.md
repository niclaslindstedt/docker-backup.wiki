# Backup files from a Docker volume

You have a Docker volume that you want to backup, but you can't/won't add the docker-backup image to that compose file.

## Solution

Create a new `docker-compose.yml` file and reference the volume using `external: true`.

```
version: '3'

services:
  backup:
    image: niclaslindstedt/docker-backup:latest
    volumes:
      - nginx-config:/volumes/nginx-config
      - /mnt/data/backups:/backup
      - /mnt/nas/backups:/lts

volumes:
  nginx-config:
    external: true
```

The backup container will then create backups of the `nginx-volume` according to the [[ cron schedule | Environment-variables#scheduling ]] and place them in the `/mnt/data/backups` folder. The backups will then be copied (and pruned) for long-term storage to `/mnt/nas/backups`.

# Backup files from another container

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
      - /mnt/data/backups:/backup
      - /mnt/nas/backups:/lts

volumes:
  nginx-config:
```

The backup container will then create backups of the `nginx-volume` according to the [[ cron schedule | Environment-variables#scheduling ]] and place them in the `/mnt/data/backups` folder. The backups will then be copied (and pruned) for long-term storage to `/mnt/nas/backups`.

# Backup files from your host computer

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

# Backup files to an S3 bucket

You want your long-term storage backups to be backed up to an S3 bucket instead of being copied to a local folder.

## Solution

Use the [elementar/s3-volume](https://github.com/elementar/docker-s3-volume) image and mount a shared volume:

```
version: '3'

services:
  s3:
    image: elementar/s3-volume
    command: /data s3://${S3_BUCKET_NAME}
    environment:
      - BACKUP_INTERVAL=${S3_BACKUP_INTERVAL} # in minutes
      - AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
      - AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
    volumes:
      - s3-volume:/data

  backup:
    image: niclaslindstedt/docker-backup:latest
    volumes:
      - sample-app-data:/volumes/sample-app-1
      - /mnt/data/backups:/backup
      - s3-volume:/lts

volumes:
  s3-volume:
```

This will read settings from the `.env` file (make a copy of `.env.example` and change the values).

# Backup files to an FTP server

You want your long-term storage backups to be backed up to an FTP server instead of being copied to a local folder.

## Solution

Create a volume using the [curlftpfs plugin](https://github.com/Valuya/docker-volume-curlftpfs):

```
docker plugin install valuya/curlftpfs:next
docker volume create -d valuya/curlftpfs:next -o address=<ip:port> -o credentials=<user:password> ftp-volume
```

Now simply mount it at `/lts` in your backup container, and you're done.

```
version: '3'

services:
  backup:
    image: niclaslindstedt/docker-backup:latest
    volumes:
      - /home/niclas/Documents:/volumes/my-documents
      - /mnt/data/backups:/backup
      - ftp-volume:/lts

volumes:
  ftp-volume:
    extenal: true
```

## Limitations

This will only work if the FTP server's root folders match the folders in the `/volumes` directory.