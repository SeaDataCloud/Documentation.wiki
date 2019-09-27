Last changed: Merret and Themis, 2019-09-27

This is for the site that runs the VRE core services: Dashboard and NextCloud. To make it easier, we'll use the example name *manatee* (the **m**aster node), and *manatee.abc.org* as its FQDM.

Example names for service nodes will be *seahorse.abc.org* (**s**eahorse for **s**ervices) and *dolphin.abc.org* (**d**olphin for **D**IVA) and *seagull.xyz.org* (an example for a service node at a different site!).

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

### Dashboard and NextCloud

They run in a common docker-compose.yml, which must be adapted with the local settings. The modifications are listed in the steps below. Some more scripts and things must be installed and configured.

Here are the steps:

* Create a directory to run the services
* Download docker-compose.yml file (currently here: https://github.com/SeaDataCloud/Documentation/wiki/Temp:-Docker-Compose-Files)
* Download healthcheck file (currently here: https://github.com/SeaDataCloud/Documentation/wiki/Temp:-Some-scripts), make it executable (I think by the user who runs docker, or by root might be enough)

```
$HOME="somewhere"
mkdir -p $HOME
cd $HOME
wget <docker-compose.yml>

mkdir HEALTH
wget <healthcheck-nginx.sh> # into HEALTH

```


* Login to the SeaDataCloud Docker Registry (for the credentials, ask Themis/Merret/Sebastian)

```
docker login registry-sdc.argo.grnet.gr
```

* Create the docker-network that all services will share:

```
docker network create vre
```

**Dashboard user database**

The dashboard uses mysql for the user database. It is included in the docker-compose.

* Create a directory that will be used by msql and will contain all the user data.
* Make sure this directory is properly backed up!!!
* TEST: Maybe this needs to be chowned to 27:27, but I am not sure!
* Download and unpack the mysql init script (by AWI) for the dashboard user database: Download on request, ask Sebastian or Merret (note to self: scp from server, `.../vredash/mysql_resources/docker-entrypoint-initdb.d_dashboard.tgz`)

```
mkdir mysql_resources
cd mysql_resources
wget <docker-entrypoint-initdb.d> # permissions?
cd ..
```


Changes in the "dashboard" section of docker-compose.yml:

* Mount ssh keys into the dashboard container in docker-compose.yml, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "../SECURITY/ssl/certs/cert_and_chain.crt" and "../SECURITY/ssl/private/priv.key".
* (Any permission change needed for the SSL certs???)
* Mount the _mysql_data_ directory as read-write to `/var/lib/mysql/`
* Change mysql passwords in docker-compose.yml (ask Sebastian or Merret)
* Adapt env variable `UNITY_REDIRECT=manatee.abc.org/vre_login/callback`
* Adapt the env variable `FORCE_ROOT_URL=manatee.abc.org`

**Authentication**

* Register the client as an OAuth client: Sebastian does this, please ask him!


**NextCloud**

* For NextCloud, make directory, readable+writeable by uid 33
* Deploy backup routine for this dir (e.g. cronjob with rsync)
* Changes in the "workspace" section of docker-compose.yml:

  * Add this server's FQDN to `trusted_domains` and to `overwritehost`
  * Add the data directory to the volume mounts

**Proxies**

Future: There will be just one proxy

* Download the nginx config files "nginx_dashboard.conf" and "nginx_workspace.conf"   (currently: https://github.com/SeaDataCloud/Documentation/wiki/Temp:-Some-scripts)

* Changes in docker-compose.yml:

  * Mount ssh keys into the proxy container in docker-compose.yml


**Synchronization service**

The synchronization service copies the data from NextCloud to the processing machines and back, using unison. If this machine runs also processing services (not just dashboard and nextcloud), the synchronization has to be done with a local directory too. In that case follow the steps for local sync in addition to the rest.

* Create OpenSSH key pair to be used to log into the remote nodes
* Copy the public key to the remote nodes (ssh-keycopy ?)
* Create a HOME directory for this service and add the docker-compose into it.

Changes to docker-compose:

* Bind-mount the nextcloud data to `/srv/syncer/source/`
* In case local sync is being used, bind-mount the local synchronization target directory to `/srv/syncer/localtarget/`