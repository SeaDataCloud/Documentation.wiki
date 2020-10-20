# How to deploy IFREMER's ERDDAP subsetting service

## Basic info

For every user, a ERDDAP container is started by a JupyterHub instance. JupyterHub does the user authentication, starts the container, and redirects the user to the container. The user's NextCloud data is also bind-mounted by JupyterHub.

The service is running on `jellyfish.argo.grnet.gr` as plain http. We are using the nginx proxy on port 443 for the SSL termination, so ERDDAP is accessible on `https://jellyfish.argo.grnet.gr/erddap`

Note: Will soon be moved to vre3.argo.grnet.gr!

## Useful info and mounts

Mounts: 

* NFS-Mounted NextCloud user directories (mounted from `/mnt/sdc-nfs-data/` to `/usr/share/userdirectories/`).
* Some ERDDAP service stuff, provided by Leo (mounted from `/home/vre/erddap_servicedata/` to `/opt/tomcat8/webapps`)
* Docker-compose file, config file, JupyterHub healthcheck file
* Healthcheck

Some info:

* JupyterHub image: `registry-sdc.argo.grnet.gr/jupyterhub_vre:20200428` (status 20201020)
* ERDDAP image: `registry-sdc.argo.grnet.gr/ifr-sdn-subset-service:20200812` (status 20201020)
* Service runs as uid 1000, called `isi_exp` in the container to be able to read/write the synced user data.
* Group gid 10004 (`ditiisi`) **TODO Check**

## Before deploying ERDDAP

The NFS-mounted user data (NextCloud data) should already be in place before starting the deployment. So make sure you have the NFS-mounted user data
ready `/mnt/sdc-nfs-data/`. This is how it should look:

```
[root@snf-7990 ~]# ls -lpah /mnt/sdc-nfs-data/
total 6.8M
drwxrwx---  27   33 1000 4.0K Oct 20 15:18 ./
drwxr-xr-x.  7 root root 4.0K Sep 14 09:19 ../
drwxrwxr-x   4   33 1000 4.0K Oct 20 05:08 admin/
drwxrwxr-x  10   33 1000 4.0K Sep 15 10:35 appdata_ocn8npls9fx3/
drwxrwxr-x   6   33 1000 4.0K Sep 15 09:15 appdata_ocz2pnx2ewe6/
drwxrwxr-x   2   33 1000 4.0K Sep 15 09:15 files_external/
-rw-rw-r--   1   33 1000  324 Sep 15 09:15 .htaccess
-rw-rw-r--   1   33 1000    0 Sep 15 09:15 index.html
-rw-r-----   1   33 1000  44K Oct 20 14:53 nextcloud.log
-rw-rw-r--   1   33 1000    0 Sep 14 12:46 .ocdata
-rw-rw-r--   1   33 1000 6.7M Oct 20 15:18 owncloud.db
drwxrwxr-x   4   33 1000 4.0K Sep 17 15:07 vre_tomandjerrymarineidorgcgfqwt7j/ # one user
drwxrwxr-x   4   33 1000 4.0K Sep 25 05:54 vre_bugsbunnymarineidorgy4773w8y/   # another user (...)
```

* **Important:** If you mount then on a different path, you must later adapt the value for `HOST_WHERE_ARE_USERDIRS` to that path in `.env`
* **Important:** If you don't use the NFS-mounted NextCloud data, but synchronized (i.e. copied) data, quite a few settings change: **TODO**


## Deployment step-by-step


* Create a directory where to store the service data (readonly, I think, TODO CHECK). In Athens, we use `/home/vre/erddap_servicedata`.
* **Important:** If you use a different directory, you must change `HOST_WHERE_IS_ERDDAP_DATA` in `.env` later on!

```
mkdir /home/vre/erddap_servicedata
cd /home/vre/erddap_servicedata/
```

* Get the the data needed by the service (called `erddap_webapps.tar.gz`, 978 MB):
** Either download the data (Leo Bruvry-Lagadec, mailto:Leo.Bruvry.Lagadec@ifremer.fr).
** Or copy it from the previous deployments, e.g. from jellyfish (in `/home/vre/erddap_servicedata/erddap_webapps.tar.gz`). If you have SSH access to GRNET's VMs, you can `scp` the data:

```
# download from jellyfish:
scp -i ~/.ssh/id_rsa_2 root@jellyfish.argo.grnet.gr:/home/vre/erddap_servicedata/erddap_webapps.tar.gz ./
# upload to new vm (change FQDM of course!):
scp -i ~/.ssh/id_rsa_2 ./erddap_webapps.tar.gz root@vre3.argo.grnet.gr:/home/vre/erddap_servicedata/
```

* Check the MD5 checksum: Should be `7dba2aafb8836844190798905cd9c62d` (on 20201020)
* Uncompress the data

```
cd /home/vre/erddap_servicedata/
md5sum erddap_webapps.tar.gz 
tar xvfz /home/vre/erddap_servicedata/erddap_webapps.tar.gz
```

* Create home dir called `erddap` (wherever you have your service directories, e.g. `/root/erddap`)
* Download docker-compose.yml, .env, config

```
mkdir /root/erddap
cd /root/erddap
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/erddap/docker-compose.yml
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/erddap/jupyterhub_config.py
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/erddap/env-jellyfish
mv env-jellyfish .env
```

Changes to `docker-compose.yml`:

* No changes, I think TODO TRUE???


Changes to `jupyterhub_config.py`:

* No changes, I think TODO TRUE??

Changes to `.env`

* Change the value of `ADMIN_PW` to some value of your choice (replace `foo`).
* Change the value of `JUPYTERHUB_CRYPT_KEY` to the result of running `openssl rand -hex 32` (replace `foo`).
* Change the value of `HOST_NAME` to the FQDM of the machine where erddap will be reachable (replace  `jellyfish.argo.grnet.gr`).

```
vi .env                 # do changes!
openssl rand -hex 32    # result goes into .env, for CRYPT_KEY!
```

* Download and deploy the healthcheck for jupyterhub, if not deployed already.
* It needs to be executable, need to run `chmod`
* **Important:** If you store it on a different path, you must adapt the value for `HEALTH` to that path in `.env`

```
# mkdir /root/HEALTH (if not exists)
cd /root/HEALTH
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/healthchecks_for_containers/healthcheck_jupyterhub.sh
chmod u+x /root/HEALTH
```

* Start the service

```
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 -f
```

* Now deploy the reverse proxy, without which the service cannot be reached from outside!

## Test the deployment

* Hub must be healthy! That takes about a minute.

```
docker ps -a | grep erddap
```

* Can you login locally at https://jellyfish.argo.grnet.gr/erddap/hub/login, using any name, and the `ADMIN_PW` ? (In this case, no data is available)
* Can you login locally at https://jellyfish.argo.grnet.gr/erddap/hub/login, using an existing VRE name, and the `ADMIN_PW` ? (In this case, data should be availble)


* **TODO**

## Maintenance

* How to change the image name: **TODO** Old!

```
cd /root/erddap
vi docker-compose.yml
# change the line:
#       DOCKER_JUPYTER_IMAGE: registry-sdc.argo.grnet.gr/ifr-sdn-subset-service:20200211-2-100

# then restart the service!

```

## How to restart the service:

```
cd /root/erddap
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 - f
# (this command has a shortcut in ~/.bashrc, called "doco")
```

## Work in progress:

* Waiting for the NextCloud data from `sdc-test.argo.grnet.gr` to be NFS mounted to `jellyfish`.



## Troubleshooting / previously solved problems

### User data

User data is expected in `/nextcloud`. It should be directly the user's data, so no directory with the user's name first, and no `files` directory, ...

The same path that is passed by the file selector must be findable on this path.

```
si_exp@d7c0bdff8a30:/usr/local/apache2$ ls -lpah /nextcloud/
total 16K
drwxr-xr-x  4 isi_exp users   4.0K Apr 15 11:57 ./
drwxr-xr-x  1 root    root    4.0K Apr 15 16:04 ../
drwxr-xr-x  4 isi_exp isi_exp 4.0K Apr 15 11:57 ERDDAP_test_data/
...
```


### Are the webapps deployed? / Redeploy

The `erddap.war` should be in `/opt/tomcat8/webapps/`, and also a `erddap` directory, created by the tomcat:

```
docker exec -it containername /bin/bash

isi_exp@d7c0bdff8a30:/usr/local/apache2$ ls /opt/tomcat8/webapps/
erddap	erddap.war
isi_exp@d7c0bdff8a30:/usr/local/apache2$ ls /opt/tomcat8/webapps/ -lpah
total 490M
drwxr-xr-x 3 isi_exp isi_exp 4.0K Apr 15 14:39 ./
drwxr-xr-x 1 isi_exp ditiisi 4.0K Mar  6 11:25 ../
drwxr-x--- 7 isi_exp isi_exp 4.0K Apr 15 14:39 erddap/
-rw-r--r-- 1 isi_exp isi_exp 490M Oct 17 10:16 erddap.war
```
To redeploy, move the `erddap.war` to a different place (tomcat should now remove the directory `erddap`), then move it back to `/opt/tomcat8/webapps/` (tomcat should then recreate the `erddap` directory).

### Enough Java heap space?

If you get a `404` when ERDDAP is loading, the memory may be a problem.

In that case, the log contains this text:

```
While trying to load datasetID=SeaDataNet_inSitu (after 2005 ms)
java.lang.RuntimeException: datasets.xml error on or before line #984: Your query produced too much data.  Try to request less data.  The request needs more memory (284 MB) than is ever safely available in this Java setup (185 MB). (TableWriterAll.cumulativeTable)

```

To check whether that's in the log:
```
docker exec -it containername /bin/bash
grep -r "more memory" /opt/tomcat8/content/erddap/erddapDirectory/logs/
```

*Increase memory (Java Heap Space)*

Please read this: https://crunchify.com/how-to-change-jvm-heap-setting-xms-xmx-of-tomcat/

Increase heap space for ERDDAP Java JVM in the docker-compose.yml:

```
   environment:
      ...
      JAVA_OPTS: '-Xms800M -Xmx800M'
```

This will be picked up in the jupyterhub_config.py:

```
JAVA_OPTS= os.environ.get('JAVA_OPTS', '-Xms200M -Xmx200M')
...
container_env['JAVA_OPTS'] = JAVA_OPTS
```

### Enough overall memory in the container?

Depending on how much memory you need, also increase overall memory for the containers in the docker-compose.yml:

```
   environment:
      ...
      MEMORY_LIMIT: '2G'
```

This will be picked up in the jupyterhub_config.py:

```
MEMORY_LIMIT = os.environ.get('MEMORY_LIMIT', '2G')
...
# https://github.com/jupyterhub/dockerspawner#memory-limits
c.Spawner.mem_limit = MEMORY_LIMIT
```



### Testing without the nginx proxy

If you want to test on port 443 but without the nginx proxy. Note that the other services that run behind the nginx will not be accessible during this! 

* Stop nginx (or leave it on if you want to keep nginx running): `cd /root/nginx && docker-compose stop`
* Make JupyterHub listen directly to outside, on port 443 (or 444 if you want to keep nginx running on 443):

```
   ports:
    - 443:8000
```

* Mount the SSL certs:

```
     # SSL cert+key
     - /root/cert/cert.pem:/srv/jupyterhub/ssl/certs/myhost_cert_and_chain.crt:rw
     - /root/cert/cert.key:/srv/jupyterhub/ssl/private/myhost.key:rw
```

* Switch on SSL:

```
   environment:
   ...
      SSL_OFF: 'false'
```

This switches on SSL termination in jupyterhub_config.py:

```
SSL_OFF = os.environ.get('SSL_OFF', 'false')
SSL_OFF = (SSL_OFF.lower() == 'true')
if not SSL_OFF:
    c.JupyterHub.ssl_cert = '/srv/jupyterhub/ssl/certs/myhost_cert_and_chain.crt'
    c.JupyterHub.ssl_key = '/srv/jupyterhub/ssl/private/myhost.key'
```

* Restart the JupyterHub: `cd /root/erddap && doco`
* If you have deployed JupsterHub on a different port than 443, you must change the port in the dashboard where users are sent! (Either temporarily on client side using the browser's HTML inspection tools, or temporarily on server side inside the dashboard container, or permanently in the dashboard image).

### To change back to proxied version:

* Only expose port 8000, not to the outside:

```
   ports:
    - 8000
```

* Unmount the SSL certs:

```
     # SSL cert+key
     #- /root/cert/cert.pem:/srv/jupyterhub/ssl/certs/myhost_cert_and_chain.crt:rw
     #- /root/cert/cert.key:/srv/jupyterhub/ssl/private/myhost.key:rw
```

* Switch off SSL:

```
   environment:
   ...
      SSL_OFF: 'true'
```
* Restart the JupyterHub: `cd /root/erddap && doco`
* Change back to port 443 in the dashboard, in case that was changed

### Locations in container

```
# the log:
isi_exp@d7c0bdff8a30:/usr/local/apache2$ ls /opt/tomcat8/content/erddap/erddapDirectory/logs/
emailLog2020-04-15.txt	emailLog2020-04-16.txt	log.txt

# the dataset config XML files:
isi_exp@d7c0bdff8a30:/usr/local/apache2$ ls /opt/tomcat8/content/erddap/
datasets.xml  datasets_profile.xml.bk  datasets_template.xml  datasets_timeserie.xml.bk  datasets_trajectory.xml.bk  erddapDirectory  images  setup.xml
```

### Getting into the container as root

```
docker exec -it -u root containername /bin/bash
```


### Dev access to container-private logs

Copying the logs and setup.xml to Leo's NextCloud:

```
# setup.xml
USER_NAME='vre_buurmanmarineidorgr8255g4x'
LOG_OWNER='vre_lbruvrylmarineidorg9tjzpyb7'

# See what's in there:
docker exec erddap-${USER_NAME} ls -lpah /opt/tomcat8/logs/
docker exec erddap-${USER_NAME} ls -lpah /opt/tomcat8/logs/
docker exec erddap-${USER_NAME} ls -lpah /opt/tomcat8/content/erddap/
docker exec erddap-${USER_NAME} ls -lpah /opt/tomcat8/content/erddap/erddapDirectory/
docker exec erddap-${USER_NAME} ls -lpah /opt/tomcat8/content/erddap/erddapDirectory/logs/

# Copy setup.xml
docker cp erddap-${USER_NAME}:/opt/tomcat8/content/erddap/setup.xml /nfs-import/${LOG_OWNER}/files/service_logs/
docker cp erddap-${USER_NAME}:/opt/tomcat8/content/erddap/erddapDirectory/logs/log.txt /nfs-import/${LOG_OWNER}/files/service_logs/
docker cp erddap-${USER_NAME}:/opt/tomcat8/logs/localhost_access_log.2020-04-28.txt /nfs-import/${LOG_OWNER}/files/service_logs/

# Chown
chown -R 33:1000 /nfs-import/${LOG_OWNER}/files/service_logs

# Check
ls -lpah /nfs-import/${LOG_OWNER}/files/service_logs/
ls -lpah /nfs-import/${LOG_OWNER}/files/service_logs/leos_container
ls -lpah /nfs-import/${LOG_OWNER}/files/service_logs/merrets_container

```




--------------------

## Old ERDDAP instructions:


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
