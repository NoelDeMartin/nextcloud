# Nextcloud

This repository contains the settings I'm using to self-host Nextcloud. You can read more about it here: [
Configuring a self-hosted Nextcloud server](https://noeldemartin.com/tasks/configuring-a-self-hosted-nextcloud-server).

## Development set up

```sh
cp .env.dev .env
mkdir data
nginx-agora install-proxy ./nginx/cloud.noeldemartin.test.conf nextcloud
nginx-agora enable nextcloud
docker compose up -d
nginx-agora start
```

## Production set up

```sh
# Env
cp .env.prod.example .env
vim .env # Fill empty variables (This may come in handy https://bitwarden.com/password-generator/)

# Mount Hetzner Storage Box using SMB/CIFS (https://www.hetzner.com/storage/storage-box)
mkdir data
sudo chown www-data:www-data data
sudo apt-get install cifs-utils
sudo apt-get install linux-modules-extra-$(uname -r)
sudo mkdir -p /etc/samba
sudo sh -c 'echo "username=<username>\npassword=<password>" > /etc/samba/credentials'
sudo chmod 600 /etc/samba/credentials
sudo vim /etc/fstab
# Append: //<username>.your-storagebox.de/backup/<nextcloud_hetzner_path> <nextcloud_path>/data cifs credentials=/etc/samba/credentials,rw,seal,hard,uid=www-data,gid=www-data,file_mode=0660,dir_mode=0770,iocharset=utf8,vers=3.1.1,mfsymlinks,wsize=65536,rsize=65536,cache=none,actimeo=0,closetimeo=0,nobrl,noserverino,_netdev 0 0
sudo systemctl daemon-reload
sudo mount -a

# Set up nginx-agora (https://github.com/NoelDeMartin/nginx-agora)
nginx-agora install-proxy ./nginx/cloud.noeldemartin.com.conf nextcloud
nginx-agora enable nextcloud

# Launch it!
docker compose up -d
nginx-agora start
```

Finally, configure backups with [rireki](https://github.com/NoelDeMartin/rireki) using the following config in `~/.rireki/projects/nextcloud.conf`:

```toml
name = "nextcloud"

[driver]
name = "custom"
frequency = 10080
timeout = 600
command = "<nextcloud_path>/scripts/backup.sh"

[store]
name = "local"
path = "/var/www/Backups/nextcloud"
```

## First launch

Here's some things I usually do after the first launch:

- Disable most apps.
- Configure email settings.
- Create a personal user (instead of using `admin`).
- Configure TOTP authentication.
- Block `.DAV` metadata folders (if the storage mount is also accessed via WebDAV, so Nextcloud skips them when scanning and refuses to create/upload them):

```sh
docker compose exec -u www-data nextcloud-aio-nextcloud php occ config:system:set forbidden_filenames 0 --value=".htaccess"
docker compose exec -u www-data nextcloud-aio-nextcloud php occ config:system:set forbidden_filenames 1 --value=".DAV"
```

## Updates

Running updates should be as easy as running the following commands, given that Nextcloud's AIO runs upgrades automatically on start up (make sure to create a backup before proceeding!):

```sh
rireki backup nextcloud --force
git pull
docker compose down
docker compose up -d
```

If you don't upgrade the server in a while, this may not work because the PHP version of new images is no longer supported. Instead of following the [manual upgrade instructions](https://github.com/nextcloud/all-in-one/blob/main/manual-upgrade.md), I've found it easier to upgrade to older Docker images instead (and repeat until you can use the latest).

Finally, make sure to check out the [version upgrade guides](https://docs.nextcloud.com/server/latest/admin_manual/release_notes/index.html#critical-changes), although they can often be ignored if you're using this AIO set up.
