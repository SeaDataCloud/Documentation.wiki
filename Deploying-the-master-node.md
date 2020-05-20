Last changed: Merret, 2020-05-20

This is for the site that runs the VRE core services: Dashboard and NextCloud. To make it easier, we'll use the example name *manatee* (the **m**aster node - in Athens this is sdc-test.argo.grnet.gr). Example names for service nodes will be any marine animal with **s** (for **s**ervices, e.g. *seagull*, *stingray*...).

**ALL OF THIS IS WIP!!**

## Prerequisites:

* VM or server running Linux (the steps below are run on Linux Debian 7)
* Hardware specs: [TODO]
* A volume (size: [TODO]) exposed as NFS for other services to mount.
* https certificate (not self-signed)
* docker and docker-compose installed (docker-compose)[https://docs.docker.com/compose/install/]
* Other services to install: wget, git [TODO: What is git for? Still needed?]

```
yum install git
yum install wget
```

* Firewall: Ports 80, 443. Currently also 8000/8001 for the Nextcloud, but this will be proxied in one of the next releases.
* The hostname vre.seadatanet.org should point to this (DNS alias? Redirect?)
* uids: The services run in containers as users 33 and 1000. If this is not convenient, you might think about mapping them (see https://docs.docker.com/engine/security/userns-remap/)

## Preparation

### Common to all machines

* Please read this page for some common stuff: https://github.com/SeaDataCloud/Documentation/wiki/Deployment-commons
* Decide on the parent directory for all things vre, e.g. `/opt/vre` in STFC or `/root/` in Athens, and create it.

### Docker registry and docker network

* Login to the SeaDataCloud Docker Registry (for the credentials, ask Themis/Merret/Sebastian), also see on the wiki page https://github.com/SeaDataCloud/Documentation/wiki/Deployment-commons
* Create the docker-network that all services will share:

```
docker network create vre
```


## Deployment

### Home directory for Dashboard and NextCloud

Dashboard and NextCloud will run in a common `docker-compose.yml`, which must be adapted with the local settings. The modifications are listed in the steps below. Some more scripts and things must be installed and configured.

* Create a directory to run the services, called `vrehome`
* Download docker-compose.yml file (https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/docker-compose.yml)

```
HOMEDIR="/opt/vre/dashboard" # Oxford
HOMEDIR="/root/vrehome"      # Athens

mkdir $HOMEDIR
cd $HOMEDIR
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/docker-compose.yml
```


### Health checks

* Healthcheck for nginx: See on the wiki page https://github.com/SeaDataCloud/Documentation/wiki/Deployment-commons
* More healthchecks: [TODO]


### Dashboard user database (mysql)

The dashboard uses mysql for the user database. It is included in the docker-compose, so you do not need to install it.

You can choose the location where mysql will store the data. You can create it in the /root/vrehome, but in some cases this partition does not have much disk, so you can choose a different location in the filesystem. The same goes for the backup directory.

* Create a directory that will be used by mysql to store the data, called `mysql_data`.
* TEST: Maybe this needs to be chowned to 27:27, but I am not sure!
* Create, somewhere on your system, a backup directory, for mysql dumps (which will be created by the mysql-dumper service in the docker-compose).
* Make sure this backup directory is properly backed up!!! --> See wiki page by Kostas: https://github.com/SeaDataCloud/Documentation/wiki/Backup

```
mkdir /wherever/is/convenient/mysql_data
# in Athens: /root/vrehome/mysql_data/

# change permissions ???

mkdir /path/to/backup/location/mysql-backup
# in Athens: /root/vrehome/mysql_backups/dashboard_mysql

# add backup mechanism for the sql dumps directory
```

The docker-compose and some other resouces:

* Create a directory in `vrehome` called `mysql_resources`.
* Download and unpack the mysql init script (by AWI) for the dashboard user database: Download on request, ask Sebastian or Merret (note to self: scp from server, `.../vredash/mysql_resources/docker-entrypoint-initdb.d_dashboard.tgz`)

```
mkdir /root/vrehome/mysql_resources
cd /root/vrehome/mysql_resources
wget <docker-entrypoint-initdb.d> # permissions?
```


Change in the "mysql" and "dumper" section of docker-compose.yml:

* Bind-mount the `mysql_data` directory to `/var/lib/mysql/` (in mysql db service) (as read-write)
* Bind-mount your backup directory to `/srv/mysql/backup` (in dumper service) (as read-write)
* Change mysql variables (`MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`) in both services (ask Sebastian or Merret for values)
* You could adapt the backup frequency (by adding a cronjob schedule under `CRON_SCHEDULE`, and then adapting the maxiumum number of seconds that may occur between two backups via `MAX_SECONDS_SINCE_LAST`), but you can leave it at the default value, which is hourly backups. They are kept for a week so this risks to occupy a bit too much space.

### Dashboard itself

Changes in the "dashboard" section of docker-compose.yml:

* Bind-mount the ssh keys into the dashboard container in docker-compose.yml
* (Any permission change needed for the SSL certs???)
* Adapt env variable `UNITY_REDIRECT=manatee.org/vre_login/callback`
* Adapt the env variable `FORCE_ROOT_URL=manatee.org`
* Adapt the env variable `syncer=http://syncer:5000/sync/bidirectional/manatee/service_host/`

### Authentication

* Register the client as an OAuth client: Sebastian does this, please ask him!


### NextCloud

* For NextCloud, make directory, readable+writeable by uid 33. This will be the directory where NextCloud stores all its persistent data. It will be mounted to the container.
* Deploy backup routine for this dir (e.g. cronjob with rsync)

```
mkdir /somewhere/nextcloud_all
chown 33:33 /somewhere/nextcloud_all

```

Changes in the "workspace" section of docker-compose.yml:

* Add this server's FQDN to `trusted_domains` - as well as the FQDN of all the processing servers, which will use NextCloud for WebDAV authentication (until the dashboard has that endpoint)
* Set `overwritehost` to this server's FQDN
* Add the data directory (`/somewhere/nextcloud_all`) to the volume mounts (mount to `/var/www/html:rw` - **not** to .../data !! That was earlier, and it was wrong and caused losing user's accounts upon reboot)


### Proxies

Future: There will be just one proxy

* Download the nginx config files "nginx_dashboard.conf" (https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_dashboard.conf) and "nginx_workspace.conf"   (https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_workspace.conf)

```
cd /root/vrehome
wget https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_dashboard.conf
wget https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_workspace.conf

```

Changes in docker-compose.yml:

* Bind-mount ssh keys into the proxy containers in docker-compose.yml.


### Synchronization service

See: https://github.com/SeaDataCloud/Documentation/wiki/Synchronization




## How to test the setup

From a user perspective:

* Your server should show the VRE login page on port 443 (and forward from 80 to 443)
* Login using Marine-ID should be possible
* Clicking the Private Workspace should be possible. Viewing the pre-installed data should be possible, and uploading/downloading data from there.
* The sync button in the private workspace should work and not throw errors - but it is currently not possible to check if the sync worked unless services are deployed.

If you have access to the server:

* Of course, the docker-compose logs should tell you whether anything fatal has happened.
* Check if the local sync worked by adapting/uploading a file into the NextCloud and syncing it, then you can see whether it was properly synced to the local sync target folder. You can also artificially create conflicts between NextCloud and the sync target and test the conflict resolution.
* Make sure to check the backup cronjob for the nextcloud data - very important not to lose our user's data!
* Make sure you also check the mysql backup - if the user database is corrupt, we're screwed...
