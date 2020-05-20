Last changed: Merret and Themis, 2019-11-26

This is for the site that runs the VRE core services: Dashboard and NextCloud. To make it easier, we'll use the example name *manatee* (the **m**aster node), and *manatee.org* as its FQDM.

Example names for service nodes will be any marine animal with **s** (for **s**ervices, e.g.  *seahorse.org*, *seagull.org*).

**ALL OF THIS IS WIP!!**

## Prerequisites:

* VM or server running Linux (the steps below are run on Linux Debian 7)
* docker and docker-compose installed (docker-compose)[https://docs.docker.com/compose/install/]

```
yum install docker
# Note: This below is not the most recent version of docker-compose, please make sure to install up to date
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o  /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
docker-compose --version 
```

* Other services to install 

```
yum install git
yum install wget
```
* Hardware specs: [TODO]
* https certificate (not self-signed)
* Firewall: Ports 80, 443. Currently also 8000 for the Nextcloud, but this will be proxied in one of the next releases.
* The hostname vre.seadatanet.org should point to this (DNS alias? Redirect?)
* uids: The services run in containers as users 33 and 1000. If this is not convenient, you might think about mapping them (see https://docs.docker.com/engine/security/userns-remap/)

## Steps:


### Preparation


Please read this page for some common stuff:

https://github.com/SeaDataCloud/Documentation/wiki/Deployment-commons


* Login to the SeaDataCloud Docker Registry (for the credentials, ask Themis/Merret/Sebastian)

See here: 
https://github.com/SeaDataCloud/Documentation/wiki/Deployment-commons


* Create the docker-network that all services will share:

```
docker network create vre
```


### Dashboard and NextCloud

They run in a common docker-compose.yml, which must be adapted with the local settings. The modifications are listed in the steps below. Some more scripts and things must be installed and configured.

Here are the steps:

* Create a directory to run the services, called `vrehome`
* Download docker-compose.yml file (https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/docker-compose.yml)
* Download healthcheck file (https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/common/healthcheck_nginx.sh), make it executable (I think by the user who runs docker, or by root might be enough)

```
cd ...where...your..services...run
mkdir vrehome
cd vrehome
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/docker-compose.yml

mkdir HEALTH
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/common/healthcheck_nginx.sh # into HEALTH
chmod u+x healthcheck_nginx.sh

```


**Dashboard user database (mysql)**

The dashboard uses mysql for the user database. It is included in the docker-compose.

* Create a directory that will be used by mysql and will contain all the user data, called `mysql_data`.
* Make sure this directory is properly backed up!!!
* TEST: Maybe this needs to be chowned to 27:27, but I am not sure!
* Create a directory in `vrehome` called `vrehome/mysql_resources`.
* Download and unpack the mysql init script (by AWI) for the dashboard user database: Download on request, ask Sebastian or Merret (note to self: scp from server, `.../vredash/mysql_resources/docker-entrypoint-initdb.d_dashboard.tgz`)
* Create, somewhere on your system, a directory for mysql dumps (which will be created by the mysql-dumper service in the docker-compose).

```
cd ...../vrehome
mkdir mysql_data
mkdir mysql_resources
cd mysql_resources
wget <docker-entrypoint-initdb.d> # permissions?
cd ..

mkdir /path/to/backup/location/mysql
```

Change in the "mysql" and "dumper" section of docker-compose.yml:

* Mount the `mysql_data` directory as read-write to `/var/lib/mysql/` (in mysql db service)
* Change mysql variables (`MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`) in both services (ask Sebastian or Merret for values)
* Mount your back directory to `/srv/mysql/backup` (in dumper service)
* You could adapt the backup frequency (by adding a cronjob schedule under `CRON_SCHEDULE`, and then adapting the maxiumum number of seconds that may occur between two backups via `MAX_SECONDS_SINCE_LAST`), but you can leave it at the default value, which is hourly backups. They are kept for a week so this risks to occupy a bit too much space.

**Dashboard itself**

Changes in the "dashboard" section of docker-compose.yml:

* Bind-mount ssh keys into the dashboard container in docker-compose.yml, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "/path/to/ssl/certs/cert_and_chain.crt" and "/path/to/ssl/private/priv.key".
* (Any permission change needed for the SSL certs???)
* Adapt env variable `UNITY_REDIRECT=manatee.org/vre_login/callback`
* Adapt the env variable `FORCE_ROOT_URL=manatee.org`
* Adapt the env variable `syncer=http://syncer:5000/sync/bidirectional/manatee/service_host/`

**Authentication**

* Register the client as an OAuth client: Sebastian does this, please ask him!


**NextCloud**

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


**Proxies**

Future: There will be just one proxy

* Download the nginx config files "nginx_dashboard.conf" (https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_dashboard.conf) and "nginx_workspace.conf"   (https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_workspace.conf)

```
cd ..../vrehome
wget https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_dashboard.conf
wget https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_workspace.conf

```

Changes in docker-compose.yml:

* Bind-mount ssh keys into the proxy containers in docker-compose.yml, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "/path/to/ssl/certs/cert_and_chain.crt" and "/path/to/ssl/private/priv.key".


**Synchronization service**

See: 
https://github.com/SeaDataCloud/Documentation/wiki/syncer/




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
