All services should run at each site. It is possible to deploy all of them on one huge server, or on several smaller servers. In the latter case, they should have fast access to some shared file system resource, e.g. NFS server or paralellel filesystem.



## Prerequisites

One large server:

* Hardware specs: TODO
* Running Linux (note: CentOS 7 might be a good choice, because currently we need to install unison 2.40, and on debian the version that is installed by apt-get is 2,48)

Several smaller servers:

* Hardware specs: TODO
* Access to a common file system (e.g. NFS, parallel filesystem ...)
* Running Linux (note: CentOS 7 might be a good choice, because currently we need to install unison 2.40, and on debian the version that is installed by apt-get is 2,48)

In both cases:

* Install: docker, docker-compose
* Ports that need to be accessible to the world (later: towards the proxy):

 * Port 8000 for incoming TCP connections (https), for DIVA
 * ....

* SSL certificates, not self-signed


## Steps

* Login to the SeaDataCloud docker registry (see instructions for Master Node on how to do that / for the credentials, ask Themis/Merret/Sebastian)

```
docker login registry-sdc.argo.grnet.gr
```

* Create the docker-network that all services will share:  (Note to self: Do they all need to run in the same, or is that requirement outdated??)

```
docker network create vre
```

### Synchronization

* Create a linux user that will run the synchronisation, ideally uid 1000 (as DIVA etc. run as uid 1000). (If this is not user 1000, you'll need some additional settings in the DIVA setup, described below).
* Install: unison version *2.40* (must be 2.40 to match the CentOS machines - if we have different versions, the sync will not work. If anyone volunteers to build a fresher version for CentOS 7, you're welcome!)
* Add the public key of the master node for login as this user
* Create a directory on the (shared) file system (readable+writable by this user) where the synchronizations will be written to.
* Make sure the user can log in via ssh from the master node (port 22, ...)
* Notify the operator of the master node (running the dashboard), which username they should be using, and make sure their public key is allowed to login to the machine as that user.

### DIVA service (GHER-ULiège)

* Pull the diva notebook image, using `docker pull abarth/divand-jupyterhub:latest`
* Notify the operator of the master node (running the NextCloud) that this host should be in the trusted_domains.
* Create a home directory for DIVA and add the docker-compose.yml, which needs to be adapted
* Also add the jupyterhub_config.py, which also needs some adaptations.
* TODO: Need crypt key??

Changes in the docker-compose.yml:

* Bind-mount the sync target directory (where the NextCloud data is synced to) to "/usr/share/userdirectories/", by adapting the path "/path/to/sync_target/" so it matches the path to the sync target on your machine.
* Bind-mount ssh key+cert into the container in docker-compose.yml, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "/path/to/ssl/certs/cert_and_chain.crt" and "/path/to/ssl/private/priv.key".
* TODO /TEST: Do we need the "JUYPTERHUB_CRYPT_KEY" env variable???
* TODO: Need to push the JHub image to registry!

Changes in the jupyterhub_config.py:

* Bind-mount the user's sync folder. In the dict called `c.DockerSpawner.volumes`, adapt the path "/path/to/sync/target" so it matches the path to your sync target.
* Add a secure password of your choice to `c.WebDAVAuthenticator.admin_pw = 'XXXXXXX'`, so you can test logging in locally without Marine-ID and WebDAV.
* Make sure the master server's FQDN is included in the `c.WebDAVAuthenticator.admin_pw = 'XXXXXXX'`. TODO: Do that via an env!
* Do not adapt the paths to the SSL certs! (These are the paths inside the containers, so they are always the same)
* If you're not okay with running as 100 (e.g. because your synchronization is not run as user uid=1000, your synced data is not readable/writable by 1000, OR if you have other concerns about using uid 1000), you can change the UID under which DIVA runs, by adapting the "XXX" in line `c.DockerSpawner.environment = {'NB_UID' : 'xxx'}`. Make sure you uncomment that line, plus the line `#c.DockerSpawner.extra_create_kwargs = {'user' : '0'}`
* TODO COnt!


### ODV service (AWI)

* Download the static data needed by this service - from where?
* Download the nginx healthcheck file (from this wiki)
* Make a home directory and add the docker-compose.yml (from this wiki), the nginx config file (from this wiki), ..
* TODO Cont
* UID - as which uid does this run???

**Changes to the docker-compose.yml**

* Change `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER` and `MYSQL_PASSWORD` (ask Sebastian or Merret for creds)
* Mount the mysql init script (TODO)
* Change `FORCE_ROOT_URL` to your server's FQDN
* Bind-Mount the static data into the container
* Bind-Mount the SSL certs into the container... TODO
* Bind-mount the local sync target into the container

### ERDDAP subsetting service (IFREMER)

* TODO

### BioQC service (VLIZ)

* TODO

### Visualisation service (Deltares)

* TODO


## How to check if it was ok

DIVA:

* seahorse.abc.org:8000 should show the JupyterHub login page. You should be able to login using a set of test credentials (how to get them? ----xxx)
