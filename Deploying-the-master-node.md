Last changed: Merret and Themis, 2019-11-26

This is for the site that runs the VRE core services: Dashboard and NextCloud. To make it easier, we'll use the example name *manatee* (the **m**aster node), and *manatee.org* as its FQDM.

Example names for service nodes will be any marine animal with **s** (for **s**ervices, e.g.  *seahorse.org*, *seagull.org*).

**ALL OF THIS IS WIP!!**

## Prerequisites:

* VM or server running Linux (the steps below are run on Linux Debian 7)
* docker and docker-compose installed (docker-compose)[https://docs.docker.com/compose/install/]

```
yum install docker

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

The synchronization service copies the data from NextCloud to the processing machines and back, using unison. If this machine also runs processing services (not just dashboard and nextcloud), the synchronization has to be done with a local directory too. In that case follow the steps for local sync in addition to the rest.

The remote nodes are all machines on which processing services are run. (TODO: If some sites have several processing nodes which share one file system, possible only one of these should be used for syncing - but this has to be tested with Sebastian, as I am not sure how the dashboard figures out where to sync to, right now).

On the local machine (where syncer runs, where NextCloud runs...):

* WIP Create user 1000 and group 100: `sudo groupadd -g 100 vre` and `sudo useradd -u 1000 -m vre -g vre` (or: `sudo useradd -u 1000 -m vre -g 100`). (WIP Possibly set a password for user vre to enable `ssh-keycopy`)
* Create a directory for syncer: `mkdir syncerhome && cd syncerhome`
* Create OpenSSH key pair to be used to log into the remote nodes: `ssh-keygen -t rsa -b 2048 -f vre-sync-key`
* Make sure the private key has only permissions by the user themselves (`0400` or `0600`), otherwise SSH will complain --> seems to be ok by default.
* Copy the public key to the remote nodes: `ssh-copy-id -i ./vre-rsync-key vre@<remotehost>`
* Check that you can ssh-login to those nodes by using that key: `ssh -i /path/to/vre-ssh-key vre@the-service-node`. The service node operators should tell you the username which you should use to login (probably `vre`). 
* Create a HOME directory for this service and add the docker-compose (https://github.com/SeaDataCloud/vre-config/blob/master/services/synchronizer/docker-compose.yml) into it, and the config file about the remote hosts (https://github.com/SeaDataCloud/vre-config/blob/master/services/synchronizer/remotehosts.json)
* Adapt the _remotehosts.json_ file to contain each service node that needs to receive user data:

  * `<remoteserver>`: This is the host name, not the FQDN (e.g. "seahorse"). This will be used 
  * domain: This is the rest of the FQDN (e.g. "argo.grnet.gr")
  * user: The name of the user that runs the services on the remote server to which you want to sync (might be `vre`, but ask the admin of the remote server).
  * dir: Directory where synced data should be stored to on the remote server.

Changes to docker-compose:

* Bind-mount the nextcloud data to `/srv/syncer/source/`, by adapting the path "/path/to/nextcloud_data" so it matches the path to the NextCloud data on your machine.
* Bind-mount ssh keys into the container in docker-compose.yml, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "/path/to/ssl/certs/cert_and_chain.crt" and "/path/to/ssl/private/priv.key".
* Bind-mount the ssh private key (with which you can ssh-login to the service machines) to "/srv/syncer/KEYS/privkey", by adapting the path "./KEYS/vre-rsync-key" so it points to your private key on your system.
* Adapt the env variable `HOST=manatee` to point to your own host (so that the service knows when to do a local sync)
* Adapt the env variable `LOCAL_URL_FOR_FORM`: No longer needed, this was for testing using an actual form...
* Adapt the env variable `WHITELIST_SERVERS`: Add all the server to which data must be synced, as comma-separated list without spaces.

In case local sync is used:

* Create a directory that serves as local sync target: The data will be copied here, used by the processing services here (i.e. read and written by DIVA, ODV, whatever runs on the machine).
* In the docker-compose, bind-mount the local synchronization target directory to `/srv/syncer/localtarget/` by adapting "/path/to/localsync/nextcloud_data/" so it points to your local sync target folder.
* The `HOST` variable in the docker-compose is important, so that the service knows when a sync is a local sync, so that it does not try connecting via SSH!
* Installing unison or rsync is _NOT_ needed, as the sync happens entirely inside the container.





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
