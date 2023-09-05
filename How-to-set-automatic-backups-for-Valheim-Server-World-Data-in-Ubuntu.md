1. Make backup startup files
```sh
sudo touch /usr/local/bin/valheimbackup && sudo chmod +x /usr/local/bin/valheimbackup
```
2. Make backup directory in steam home folder called backups
```sh
sudo mkdir /home/steam/backups
```
3. Edit backup file for Valheim
```sh
vi /usr/local/bin/valheimbackup
```

```sh
#!/bin/bash

## Get the current date as variable.
TODAY="$(date +%Y-%m-%d)"

## Clean up files older than 2 weeks. Create a new backup.
find /home/steam/backups/ -mtime +14 -type f -delete

## replace *yourWorldName* with your world name

systemctl stop valheimserver*yourWorldName*.service

#Wait for RAM to offload to .db and .db.old
#allows for the closing of the databases.
sleep 20

## replace *yourWorldName* with your world name

systemctl start valheimserver_*yourWorldName*.service
## Tar Section. Create a backup file, with the current date in its name.
## Add -h to convert the symbolic links into a regular files.
## Backup some system files, also the entire `/home` directory, etc.
## --exclude some directories, for example the the browser's cache, `.bash_history`, etc.
tar zcvf "/home/steam/backups/valheim-backup-$TODAY.tgz" /home/steam/.config/unity3d/IronGate/Valheim/(Your World Name)/* 
chown steam:steam /home/steam/backups/valheim-backup-$TODAY.tgz
```

Conduct manual backup

type 
```sh
valheimbackup
```

Now to set automatically.... which I dont know if this is bad or good but whatever... I would shutdown the server with nobody on it and then do the backup... I am unclear on the amount of possible data loss... or corrupter evil demons that can happen to server world data.... still testing... and playing around

Make a crontab: 


This is for hourly backups
```sh
0 * * * * /usr/local/bin/valheimbackup > /var/log/valheimbackup-cron.log 2>&1
```

This is for nightly backups, if you want to increase or decrease time, research making crontabs....

```sh
 15 1 * * * /usr/local/bin/valheimbackup > /var/log/valheimbackup-cron.log 2>&1
```

If you want more examples:

https://crontab.guru/examples.html

