# How to deploy IFREMER's ERDDAP subsetting service

## Basic info

For every user, a ERDDAP container is started by a JupyterHub instance. JupyterHub does the user authentication, starts the container, and redirects the user to the container.

The service is running on `jellyfish.argo.grnet.gr`, port 444, as plain http, as we will try to use the nginx proxy for the SSL termination - Kostas is working on this (2020-02-12)!

## Deployment

* JupyterHub image: `registry-sdc.argo.grnet.gr/jupyterhub:20200211_erddap-2`
* ERDDAP image: `registry-sdc.argo.grnet.gr/ifr-sdn-subset-service:20200211-2-100` (the `100` stands for the image version running with uid `1000`).
* Service runs as uid 1000, to be able to read/write the synced user data.

Mounts: 

* Synced NextCloud user directories, from `/home/vre/nextcloud_data/` to `/nextcloud`
* Some ERDDAP service stuff, provided by Leo, from `/home/vre/erddap_servicedata/` to `/opt/tomcat8/webapps`

## How to change the image name:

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

* We switched off SSL in JuypterHub (by commenting-out the ssl settings in jupyterhub_config.py)
* Kostas made nginx redirect from `jellyfish.argo.grnet.gr/erddap` to port 444
* Now we tried passing `HOST_NAME=jellyfish.argo.grnet.gr/erddap` and `PORT_NAME=443` to ERDDAP (in docker-compose.yml), let's see if that does the trick!
* Check if all works on: https://jellyfish.argo.grnet.gr/erddap
* Check if all works on: http://jellyfish.argo.grnet.gr:444
* This also has to be adapted in the dashboard then! In the `POST` form that sends the user to the service!!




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

### Enough memory / enough Java heap space?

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

**Overall container memory:**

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