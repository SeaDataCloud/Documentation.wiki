Last changed: Merret, 2020-05-20

This is for the site that runs the VRE core services: Dashboard and NextCloud. To make it easier, we'll use the example name *manatee* (the **m**aster node - in Athens this is sdc-test.argo.grnet.gr). Example names for service nodes will be any marine animal with **s** (for **s**ervices, e.g. *seagull*, *stingray*...).

**ALL OF THIS IS WIP!!**

## Prerequisites:

* VM or server running Linux (the steps below are run on Linux Debian 7)
* Hardware specs: [TODO]
* A volume (size: some GB [TODO]) exposed as NFS for other services to mount. See this wiki page: https://github.com/SeaDataCloud/Documentation/wiki/Deploying-NFS-Share-at-a-node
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
* Create the docker-network that all user-facing services will share:

```
docker network create vre_proxy
```


## Deployment

### Home directory for Dashboard and NextCloud

Dashboard and NextCloud will run in a common `docker-compose.yml`, which must be adapted with the local settings. The modifications are listed in the steps below. Some more scripts and things must be installed and configured.

* Create a directory to run the services, called `dashboard` (in Athens it's called `vrehome`).
* Download docker-compose.yml file (https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/docker-compose.yml)

```
mkdir /opt/vre/dashboard # in Oxford
cd /opt/vre/dashboard    # in Oxford
#mkdir /root/vrehome # in Athens
#cd /root/vrehome    # in Athens

wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/docker-compose.yml
```


### Health checks

* Healthcheck for nginx: See on the wiki page https://github.com/SeaDataCloud/Documentation/wiki/Deployment-commons
* More healthchecks: [TODO]


### Dashboard user database (mysql)

The dashboard uses mysql for the user database. It is included in the docker-compose, so you do not need to install mysql.

You can choose the location where mysql will store the data. You can store it in the /opt/vre/dashboard/mysql_data, but in some cases this partition does not have much disk, so you can choose a different location in the filesystem. The same goes for the backup directory.

* Create a directory that will be used by mysql to store the data, called `mysql_data`.
* TEST: Maybe this needs to be chowned to 27:27, but I am not sure!
* Create a backup directory called `mysql_backups`. (This is where the _mysql-dumper_ service, which is also in the docker-compose file, will store its SQL dumps).
* Make sure this backup directory is properly backed up!!! --> See wiki page by Kostas: https://github.com/SeaDataCloud/Documentation/wiki/Backup

```
# create dir for data:
mkdir /opt/dashboard/mysql_data   # or wherever you have space
#mkdir /root/vrehome/mysql_data   # in Athens

# + change permissions ???

# create dir for dumps:
mkdir /opt/dashboard/mysql_backups                   # or wherever you have space
#mkdir /root/vrehome/mysql_backups/dashboard_mysql   # in Athens

# + add backup mechanism for the sql dumps directory
```

The docker-compose and some other resouces:

* Create a directory in `dashboard` called `mysql_resources`.
* Download and unpack the mysql init script (by AWI) for the dashboard user database: Download on request, ask Sebastian or Merret (note to self: `.../vredash/mysql_resources/docker-entrypoint-initdb.d_dashboard.tgz`)

```
mkdir /opt/vre/dashboard/mysql_resources # at STFC
cd  /opt/vre/dashboard/mysql_resources   # at STFC
#mkdir /root/vrehome/mysql_resources     # at GRNET
#cd  /root/vrehome/mysql_resources       # at GRNET

wget <docker-entrypoint-initdb.d>

# permissions?
```


Change in the "mysql" and "dumper" section of docker-compose.yml:

* Bind-mount the `mysql_resources` directory to `/var/lib/mysql/` (in mysql db service) (as read-write)
* Bind-mount your backup directory `mysql_backups` to `/srv/mysql/backup` (in dumper service) (as read-write)
* Change mysql variables (`MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`) in both services (ask Sebastian or Merret for values)
* You could adapt the backup frequency (by adding a cronjob schedule under `CRON_SCHEDULE`, and then adapting the maxiumum number of seconds that may occur between two backups via `MAX_SECONDS_SINCE_LAST`), but you can leave it at the default value, which is hourly backups. They are kept for a week so this risks to occupy a bit too much space.

### Dashboard itself

Changes in the "dashboard" section of docker-compose.yml:

* Bind-mount the ssh keys into the dashboard container in docker-compose.yml
* (Any permission change needed for the SSL certs???)
* Adapt env variable `UNITY_REDIRECT=manatee.org/vre_login/callback` (FQDN of this server + `/vre_login/callback`)
* Adapt the env variable `FORCE_ROOT_URL=manatee.org` (FQDM of this server)
* Adapt the env variable `syncer=http://syncer:5000/sync/bidirectional/manatee/service_host/` [TODO]

### Authentication

* Register the client as an OAuth client: Sebastian does this, please ask him!


### NextCloud and NFS

You can choose the location where NextCloud will store the users' data. You can store it in the /opt/vre/dashboard/nextcloud_data/, but in some cases this partition does not have much disk, so you can choose a different location in the filesystem.

The directory has to be **exposed as NFS** or a similar way of letting other VMs in this data centre access the data.

* Make a directory `nextcloud_data` where NextCloud stores all its persistent user data. It should be owned by `33:33` and will be mounted to the container.
* This directory should be exposed for services running in the same data centre, but on different VMs, i.e. as NFS  (or on some shared filesystem, or whatever. In Athens, it is an NFS server!)
* Make sure this directory is properly backed up!!! --> See wiki page by Kostas: https://github.com/SeaDataCloud/Documentation/wiki/Backup
* Also, create a directory for other NextCloud things, called `nextcloud_settings`.

```
# for user data
#mkdir /opt/vre/dashboard/nextcloud_data  # in Oxford
#mkdir /nfs-export                        # in Athens
chown 33:33 /opt/vre/dashboard/nextcloud_data

# for settings:
#mkdir /opt/vre/dashboard/nextcloud_settings # in Oxford
#mkdir /root/vrehome/nextcloud               # in Athens
# permissions?
```

Changes in the "workspace" section of docker-compose.yml:

* Add this server's FQDN to `trusted_domains` - as well as the FQDN of all the processing servers, which will use NextCloud for WebDAV authentication (until the dashboard has that endpoint)
* Set `overwritehost` to this server's FQDN
* Bind-mount the data directory (`/.../nextcloud_data`) to `/var/www/html/data:rw`
* Bind-mount the other directory (`./nextcloud_settings`) to `/var/www/html:rw`


### Proxies

Future: There will be just one proxy

Download the **3** nginx config files:

1. "nginx_dashboard.conf" (https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_dashboard.conf),
2. "nginx_workspace.conf" (https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_workspace.conf), and
3. "nginx_workspace_http.conf" (https://github.com/SeaDataCloud/vre-config/blob/master/vrehome/nginx_workspace_http.conf).

Then adapt the hostname inside them! **TODO explain**

```
cd /opt/vre/dashboard/ # in Oxford
# cd /root/vrehome     # in Athens
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/nginx_dashboard.conf
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/nginx_workspace.conf
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/vrehome/nginx_workspace_http.conf
```

Changes in docker-compose.yml:

* Bind-mount ssh keys into the proxy containers in docker-compose.yml.

Now is the time to run it!!!

```
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 -f
```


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
