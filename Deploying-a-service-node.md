All services should run at each site. It is possible to deploy all of them on one huge server, or on several smaller servers. In the latter case, they should have fast access to some shared file system resource, e.g. NFS server or parallel filesystem.



## Prerequisites

One large server:

* Hardware specs: A lot :) [TODO specify]
* Running Linux (note: CentOS 7 might be a good choice, because currently we need to install unison 2.40, and on debian the version that is installed by apt-get is 2,48)

Several smaller servers:

* Hardware specs: A bit less [TODO specify by service]
* Access to a common file system (e.g. NFS, parallel filesystem ...) --> See wiki page by Krish: https://github.com/SeaDataCloud/Documentation/wiki/Deploying-NFS-Share-at-a-node
* Running Linux (note: CentOS 7 might be a good choice, because currently we need to install unison 2.40, and on debian the version that is installed by apt-get is 2,48)

In both cases:

* Install: docker, docker-compose
* Ports that need to be accessible to the world (later: towards the proxy):

 * Port 8000 for incoming TCP connections (https), for DIVA
 * Port 8002, same, for ERDDAP
 * Port 8003, same, for visualisation
 * Port 8191, same, for ODV
 * .... [TODO Add ports for other services]

* SSL certificates, not self-signed


Need for disk space

* Space for user directories. B2DROP allows for 2 GB per user, so this is a first number for orientation. During test phase, we can go with less.
* ODV Static Data: 3.8 GB and 2.9 GB
* Probably static data from other services, but this is not clear yet.
* Space for docker images, running containers, ...


## Steps (to be done on every service node)

### General

These are needed for any service node, whether you just just one service or all of them. (Not all services use synchronization yet, but in the end, they might all need it, so maybe already install and test it now).

* Notify the operator of the master node (running the NextCloud) that this host should be in the `trusted_domains`, so that the services can login using WebDAV [TODO TEST: Port also needed, or domain enough?] [FUTURE TODO: Check if this is still necessary, once the login is no longer using NextCloud but the dashboard endpoint].
* Login to the SeaDataCloud docker registry (see instructions for Master Node on how to do that / for the credentials, ask Themis/Merret/Sebastian)

```
docker login registry-sdc.argo.grnet.gr
```

* Create the docker-network that all services will share:  [TODO: Verify if they all need to run in the same, or is that requirement outdated??]

```
docker network create vre
```

### Synchronization 

**Needed by (almost) all services, esp. ODV and DIVA (others will follow)**

* Create a linux user that will run the synchronisation. Ideally, use uid 1000, as Jupyter Notebooks and many other existing docker images run as uid 1000 by default. (If you do not use user 1000, you'll need some additional settings in the DIVA setup, described below).  We suggest the name `vre`.

```
# Suggestion (TODO: TO BE TESTED):
sudo groupadd -g 100 vre
sudo useradd -u 1000 -m vre -g vre

# Set a password (needed for ssh login later):
sudo passwd vre # type password for the user, twice!

# Possibly need to enable ssh for this user here:
vi /etc/security/access.conf
```

What to change in `/etc/security/access.conf`:  Add the line `+ : vre : ALL` **before (!!!)** this line: `- : ALL : ALL`

* **Install unison version 2.40 (!)** (must be 2.40 to match the CentOS machines - if we have different versions, the sync will not work. If anyone volunteers to build a fresher version for CentOS 7, you're welcome!)
* Create a directory on the (shared) file system (readable+writable by this user) where the synchronizations will be written to. We will refer to this directory as the local `SYNC_TARGET`
```
# suggested directory:
SYNC_TARGET="/srv/seadata/vre/sync"
mkdir "/srv/seadata/vre/sync"
# TODO: Maybe /var/seadata/vre might be better?
# TODO: If a mounted NFS is used, this will be /mnt/something?
# TODO: Any chowning, chmoding needed?
```

* Notify the operator of the master node (running the dashboard), which username they should be using, and make sure their public key is allowed to login to the machine as that user (add the public key of the master node for login as this user)
* Ask the operator of the master node to test whether they can log in via ssh as this user from the master node (i.e. ssh port is open for the master node) via `ssh -i /path/to/ssh-key/on/master-node vre@the-service-node`



Note:

If during your tests, you accidentally delete the data on the "target", you will get the error `The root of one of the replicas has been completely emptied. Unison may delete everything in the other replica` when you try the next synchronization.

You can repair this easily:

* Run a one-directional synchronization (rsync) to restore the data.
* Then retry the bi-directional synchronization (unsion) to check if it worked fine, and to make sure the unison-archive-files are up to date.

See:

```

# Try syncing and run into conflict/error:
wget -O- http://orca.dkrz.de:5000/sync/bidirectional/dkrz/bluewhale/fritz/conflict/prefer_newer
# HTTP request sent, awaiting response... 500 INTERNAL SERVER ERROR

# Log output:
syncer_1  | 2019-12-11 11:42:06,816 - synchronizer - WARNING - FAIL: a fatal error occurred, or the execution was interrupted.
syncer_1  | 2019-12-11 11:42:06,817 - synchronizer - ERROR - Syncing failed: Contacting server... Connected [//xxx/fritz/files/Work -> //bluewhale.dkrz.de//xxx/sync_target/fritz_sync] Looking for changes   Waiting for changes from server Reconciling changes The root of one of the replicas has been completely emptied. Unison may delete everything in the other replica.  (Set the  'confirmbigdel' preference to false to disable this check.)  

# Run one-directional sync to bring data back:
wget -O- http://orca.dkrz.de:5000/sync/to_remote/dkrz/bluewhale/fritz/execute
# HTTP request sent, awaiting response... 200 OK

# See that data is back:
# on target server:
sudo ls -lpah /xxx/sync_target/fritz_sync
total 20K
drwxr-xr-x. 2 vre vre 123 Dec 11 12:44 ./
drwxr-xr-x. 3 vre vre  24 Dec 11 12:43 ../
-rw-r--r--. 1 vre vre  27 Dec 10 18:09 MYTESTFILE_src_51.txt
-rw-r--r--. 1 vre vre  27 Dec 10 18:09 MYTESTFILE_tgt_92.txt

# Run bidirectional sync to check if it worked (and to make sure archive files are ok):
wget -O- http://orca.dkrz.de:5000/sync/bidirectional/dkrz/bluewhale/fritz/conflict/prefer_newer
# HTTP request sent, awaiting response... 200 OK

# Yeah!

```

## Steps (per service)

There may be separate machines for ODV, DIVA, etc. so in that case, only follow the steps of that service.

### DIVA service (GHER-ULiège)

* Create a home directory for DIVA, call it `vrediva`, and add the `docker-compose.yml` (https://github.com/SeaDataCloud/vre-config/blob/master/services/diva/docker-compose.yml), which needs to be adapted
* Also add the `jupyterhub_config.py` (https://github.com/SeaDataCloud/vre-config/blob/master/services/diva/jupyterhub_config.py), which also needs some adaptations.
* Pull the diva notebook image, using `docker pull abarth/divand-jupyterhub:latest` [TODO: Ideally we have a tag with a date, so we can control the update, and always know which image is running]. (Note, in case someone is confused: The image is called "divand-jupyterhub", but this image does not contain the actual hub, rather it contains the Notebook!)
* FOR TEST RUN: Create a directory called "johndoe_sync" inside your sync target directory (`/path/to/sync_target/`), place a few test files into it, and chown it all to 1000:100. (In the real setup, this folder will be created by the synchronization server, so the JupyterHub can relay on an existing directory).

Changes in the docker-compose.yml:

* FOR TEST RUN: Replace the JupyterHub image name by `registry-sdc.argo.grnet.gr/simple-jhub:20190917`
* Bind-mount the sync target directory (where the NextCloud data is synced to) to `usr/share/userdirectories/`, by adapting the path `/path/to/sync_target/` in the line `- /path/to/sync_target/:/usr/share/userdirectories/:rw` so it matches the path to the sync target on your machine.
* Bind-mount ssh key+cert into the container, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: `/path/to/ssl/certs/cert_and_chain.crt` and `/path/to/ssl/private/priv.key`.
* The cert_and_chain file should also contain the private key added to the top of the chain file.
* Run `openssl rand -hex 32`and use the value as the environment variable `JUYPTERHUB_CRYPT_KEY`, which is needed for the Authentication package (see https://jupyterhub.readthedocs.io/en/stable/reference/authenticators.html#authentication-state for more info).
* [TODO: Need to push the JHub image to registry!]

Changes in the jupyterhub_config.py:

* Bind-mount the user's sync folder. In the dict called `c.DockerSpawner.volumes`, adapt the path `/path/to/sync/target` so it matches the path to your sync target. Note that this **has** to be an absolute path, starting with `/` and not with `./`. Otherwise JupyterHub will fail to spawn a container (`docker.errors.APIError: 400 Client Error: Bad Request ("create ./xxx/xxx: "./xxx/xxx" includes invalid characters for a local volume name, only "[a-zA-Z0-9][a-zA-Z0-9_.-]" are allowed. If you intended to pass a host directory, use absolute path")`).
* FOR TEST RUN with DummyAuthenticator: Change the `c.JupyterHub.authenticator_class = 'webdavauthenticator.WebDAVAuthenticator'` to `c.JupyterHub.authenticator_class = 'dummyauthenticator.DummyAuthenticator'`, and add a line `c.DummyAuthenticator.password = "your-pw-of-choice"` (with a password of your choice here). 
* Add a secure password of your choice to `c.WebDAVAuthenticator.admin_pw = 'XXXXXXX'`, so you can test logging in locally without Marine-ID and WebDAV.
* Make sure the master server's FQDN is included in the `c.WebDAVAuthenticator.allowed_webdav_servers = ["https://bla", "https://foo"]`. TODO: Do that via an env!
* Do not adapt the paths to the SSL certs! (These are the paths inside the containers, so they are always the same)
* If you're not okay with running as 100 (e.g. because your synchronization is not run as user uid=1000, your synced data is not readable/writable by 1000, OR if you have other concerns about using uid 1000), you can change the UID under which DIVA runs, by adapting the "XXX" in line `c.DockerSpawner.environment = {'NB_UID' : 'xxx'}`. Make sure you uncomment that line, plus the line `#c.DockerSpawner.extra_create_kwargs = {'user' : '0'}`
* [TODO Forgot anything?]


Did we succeed?

* TEST RUN: Go to https://hour-host:80/ and try to login with username `johndoe` and the password you configured in `jupyterhub_config.py`. You should be able to login, and to view your created testfile.


### Fileselector service

**To be deployed on master-node, or on service-node?? On each service node?? On each service node, I think.**

* Create a home directory for the fileselector, call it `fileselector`. Cd into it and add the following files:
* docker-compose.yml (https://github.com/SeaDataCloud/vre-config/blob/master/services/fileselector/docker-compose.yml)
* nginx_fileselector.conf (https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/fileselector/nginx_fileselector.conf)

**Changes to the docker-compose.yml**

* In case your local `SYNC_TARGET` path is not `/srv/seadata/vre/sync`, adapt it in the `volumes` section, by adapting the left part of this line, to point to your `SYNC_TARGET`: `    - /srv/seadata/vre/sync:/var/www/html/fileselector/storage/app/data`
* Adapt the dashboard url, by adapting the line `dashboard_url: https://manatee.org`, so that the fileselector can request the dashboard. This url depends probably on the location of the fileselector, if it is together with the dashboard on a machine, or if it is on another machine than the dashboard:

  * If dashboard and fileselector are **not** on the same machine: Use the FQDN of the dashboard, and https (to be tested): `https://manatee.org` (replace manatee.org by the FQDN of the master node).
  * If dashboard and fileselector **are** on the same machine: Use `http://dashboard`, as they are connected to the same docker network.
* If your docker network is not called `vre`, please adapt it (i.e. the section `networks:   sdcvre_vre-dev:`).
* Bind-mount ssh keys into the proxy container, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "/path/to/ssl/certs/cert_and_chain.crt" and "/path/to/ssl/private/priv.key".
* Download the nginx healthcheck file (from https://github.com/SeaDataCloud/vre-config/blob/master/common/healthcheck_nginx.sh) and make sure it is executable (chmod 754 healthcheck_nginx.sh). This file might potentially be used by other services too, so you could save it either to the service's home directory, or to a common location. (If you deployed ODV already, the healthcheck file should be sitting somewhere already).
* Bind mount the nginx health check script into the proxy container, by replacing the path `../HEALTH/healthcheck_nginx.sh` to the path of the healthcheck script on your machine. 


**Changes to the nginx_fileselector.conf**

* Change all occurrences of `seagull.org` to your server's FQDN (where this service is running). This makes sure that cookies and redirects use the correct URL, as the server itself inside the container behind the proxy is not aware of its own URL.
* Any other? I think that's all?

The file selector should now be available using https on port 7788 (where a nginx proxy listens and does the SSL termination for the actual file selector that does not listen on any port outside).

### ODV New 2019-12-12

Started by Sebastian and Merret, 12.12.2019

* Make directory for ODV and a subdirectory for mysql
* Download the docker-compose.yml, the nginx config, and the data
* Make some changes to docker-compose.yml

```
mkdir ODV
cd ODV

curl -O https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/odv/docker-compose.yml
curl -O https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/odv/nginx_proxy.conf
curl -O  https://webodv.awi.de/download/ODV.tgz
curl -O https://webodv.awi.de/download/odv_5.1.7beta_linux-amd64_ubuntu-18.04.tgz
curl -O https://webodv.awi.de/download/settings_webodv.tgz

tar xfz ODV.tgz
tar xfz odv_5.1.7beta_linux-amd64_ubuntu-18.04.tgz
tar xfz settings_webodv.tgz

# Make empty dir for mysql data:
mkdir mysql_data_persistent

```

Changes in docker-compose.yml:

* Change the path  `/path/to/your/sync/target` to where your synchronizer sends the Nextcloud data to (sync target, defined during synchronizer setup - we suggested to use `/srv/seadata/vre/sync` so that's likely your candidate).
* Change the setting `FORCE_ROOT_URL` to your machine's FQDN
* Change the `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER` and `MYSQL_PASSWORD` (ask Sebastian or Merret for values)
* Set the same values in the database's healthcheck line (`test: "/usr/bin/mysql --user=XXXXX --password=XXXXX --silent --execute \"SELECT 1;\""`, use the same values as `MYSQL_USER` and `MYSQL_PASSWORD`)
* Change the `DASHBOARD_URL` to your dashboard's FQDN (and port)
* Change path to SSL certs so that they point to your SSL certs (and make sure that your private key has permission `400`)
* Change path to nginx health check so that they point to your nginx healthcheck file.

Note: On sdc-test.argo.grnet.gr, we have called the `db_odv` container `db`, for test reasons, and because on this machine, there is no other container of that name in the `vre` docker-network. On orca, or all machines that have dashboard and odv on the same machine, it must be called `odv_dc` to avoid name conflicts.

### ODV service (AWI)


**Static data**

* Choose a directory that will contain the static data needed by ODV (say, `/path/to/static_data/data_for_ODV/`). This may be inside the ODV directory or anywhere on the filesystem.
* Download the static data into it. There are two batches:

  * Extractor data (will be bind-mounted to `/var/www/html/ODV_Data`, read-permission is enough): Ask Sebastian for the data.
  * Basemaps data / bathymetry (will be bind-mounted to `/root/ODV` with read+write permissions): Ask Sebastian for the data. (1.6 GB file)

* Unzip the ODV.tgz (then it is 2.9 GB) and chown them to root:root
* tbd: Extractor data! [TODO] Unzip (then it is 3.8 GB), and probably chown...

```
mkdir -p /path/to/static_data/data_for_ODV/

# basemaps:
mkdir /path/to/static_data/data_for_ODV/basemaps
cd /path/to/static_data/data_for_ODV/basemaps
wget <tbd>
tar xvzf ODV.tgz
chown -R root:root ./ODV
cd ..

# extractor data
mkdir /path/to/static_data/data_for_ODV/extractor
cd /path/to/static_data/data_for_ODV/extractor
# wget <tbd>
# Probably the same: Untar and chown...
# ...
# ...

```


**Actual ODV service**

* Make a home directory for this service and call it `vreodv`
* Add the docker-compose.yml (https://github.com/SeaDataCloud/vre-config/blob/master/services/odv/docker-compose.yml), the nginx config file `nginx_proxy.conf` (https://github.com/SeaDataCloud/vre-config/blob/master/services/odv/nginx_proxy.conf)
* In the directory, make another directory `mysql_resources`, which you add the unzipped mysql init script, which Merret and Sebastian can send to you by email (`mysql_resources/docker-entrypoint-initdb.d_webodv.tgz`, md5sum 66170646e0eec8aa1577924923f181ff)
* Download the nginx healthcheck file (from https://github.com/SeaDataCloud/vre-config/blob/master/common/healthcheck_nginx.sh) and make sure it is executable (`chmod 754 healthcheck_nginx.sh`). This file might potentially be used by other services too, so you could save it either to the service's home directory, or to a common location.
* [TODO: UID - as which uid does this run??? Apache as 33, ODV backend as root, will switch soon ?]
* [TODO Forgot anything?]


**Changes to the docker-compose.yml**

* Change `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER` and `MYSQL_PASSWORD` (ask Sebastian or Merret for creds).
* Add the same values in the line `test: "/usr/bin/mysql --user=XXXXX--password=XXXXX--silent --execute \"SELECT 1;\""`.
* Mount the mysql init script: It has to be (unzipped and) available inside the container as `/docker-entrypoint-initdb.d`. If the unzipped script is named `docker-entrypoint-initdb.d` and sits in the subdirectory `mysql_resources` of the service's home directory, there is no need to change anything. Otherwise, adapt the line `    - ./mysql_resources/docker-entrypoint-initdb.d:/docker-entrypoint-initdb.d` so that the left path points to the unzipped script.
* Change `FORCE_ROOT_URL` to your server's FQDN (without `https` or `http`, as that will be added by the `FORCE_SCHEME` setting).
* Bind-Mount the static data into the container:

  * Replace `/path/to/static_data/data_for_ODV/basemaps/ODV` by your path
  * Replace `/path/to/static_data/data_for_ODV/extractor/ODV_Data` by your path

* Bind-Mount the SSL certs into the container... TODO
* Bind-mount the local sync target into the container

**Did it work?**

Try `<myhostname>:8191` (from any machine) with curl or browser and check if HTML comes back. 

If not, here's a few things you might try to find out more about where your problem lies.

**Health**

Check health of the containers: `docker ps -a`. Are they all healthy? (`vreodv_webodv_1`, `vreodv_db_odv_1`, `vreodv_nginx_1` ?)

**ODV or proxy problem?**

Check if ODV is serving its content:

```
# on the host:
docker exec -it odv_webodv_1 /bin/bash
# Now you are inside the container's shell, now run:
curl localhost:80 # this should give you some HTML:  <div class="col-sm-4 jumbotron"><h1>Virtual Research Environment</h1></div> ...
```

If HTML comes through, then probably the proxy is the error.


**Check for SSL problems**

* In `docker-compose.yml`: change `8191:443` to `8191:80`
* In `nginx_proxy.conf`: Change `    listen       443 ssl;` to `    listen       80;`
* Restart the containers (`docker-compose stop && docker-compose start` should be enough, otherwise try `docker-compose down && docker-compose up`). Can you now get HTML from http://<hostname>:80 ?

If you can see HTML content now, something is wrong with SSL. Check the permissions of your public and private key. Check inside the container (`docker exec -it vreodv_nginx_1 /bin/bash`) whether they are at the expected locations (`/etc/ssl/certs/myhost.crt` and `/etc/ssl/private/myhost.key`).


**Check if nginx serves content internally**

Let's check if you can get the content on localhost, inside the nginx container:

```
docker exec -it vreodv_nginx_1 /bin/bash
# Now you are inside the container's shell, now run:
apt-get update && apt-get install -y curl
curl localhost:80 # if you switched to plain http
# Does this return HTML content?
exit # to exit container's shell
```

If you can see the HTML content there, but not outside the container, it might be some networking / DNS / iptables problems. They might not be related to the VRE services, but to your environment. They are very hard to debug from outside, so please try to find someone knowledgeable at your organisation. If you solve your problem, feel free to indicate in this wiki, so other deployers may profit!



### ERDDAP subsetting service (IFREMER)

10 February 2020

ERDDAP runs as one container per user, spawned by JupyterHub.

What settings are needed?

* At the moment, ERDDAP still runs as uid `25849` and gid `10004`. This will be a problem once they will want to read user data.
* As the ERDDAP service listens, inside its container, at port `8091`, we need to point JupyterHub to this port. By default, JuypterHub tries to access the service on port `8888` (Notebook's default server), so we change this by adding to JupyterHub config: `c.DockerSpawner.port=8091` and `c.DockerSpawner.container_port=8091`.
* The ERDDAP service needs two volume mounts with static data: `/erddapData` and `/opt/tomcat8/webapps`. Or rather, the `/erddapData` can be removed, instead we'll user the private user's workspace, mounted `/nextcloud`.
* The ERDDAP expects the environment variables `HOST_NAME` and `PORT_NAME`. These must be set in the docker-compose, and then added to the container's env, in jupyterhub_config.py.

Additions/changes in jupyterhub_config.py:

```
# PORT
c.DockerSpawner.port=8091
c.DockerSpawner.container_port=8091

# Tell the service where it will listen:
container_env['POST_NAME'] = os.environ['PORT_NAME']
container_env['HOST_NAME'] = os.environ['HOST_NAME']

# Add the two directories:
c.DockerSpawner.volumes = {
    HOST_LOCATION_USERDIRS+'/{username}/': USERDIR_INSIDE_CONTAINER+'/nextcloud',
    '/scratch/vre/erddap/static_data/runtime/data/':'/erddapData', # deprecated
    '/scratch/vre/erddap/static_data/runtime/tomcat/erddap-webapps/':'/opt/tomcat8/webapps',
}
```


docker-compose.yml:

```
      DOCKER_JUPYTER_IMAGE: registry-sdc.argo.grnet.gr/ifr-sdn-subset-service:20200210
      RUN_AS_USER: 25849
      RUN_AS_GROUP: 10004
      HOST_NAME: 'bluewhale.dkrz.de'
      PORT_NAME: 8888

```


### BioQC service (VLIZ)

* TODO

### Visualisation service (Deltares)

```
mkdir deltares
cd deltares
touch nginx-deltares.conf
touch docker-compose.yml
```

* So far, their images are not pushed to the GRNET registry, so they have to be built manually


## How to check if it was ok

ODV:

* https://seahorse.org:8191 should show a HTML page with title **Virtual Research Environment**
* https://seahorse.org:8191/sdc should show a HTML page with title **SeaDataCloud Data Extraction Services**
* https://seahorse.org:8191/import_service_init should show a HTML page with title **xyz**
* https://seahorse.org:8191/quality_control_start redirects back to the first

Without logging in/without the NextCloud connected, these services have no access to the user directory (to store data in), so they are not really functional. [TODO: True?]

[TODO: Do I need to be logged in for that?]

DIVA:

* https://seahorse.org/ should show the JupyterHub login page. You should be able to login using a set of test credentials (you would have set the test credentials in jupyter-config.py)
