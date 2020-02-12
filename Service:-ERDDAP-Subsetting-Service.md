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

To change back to working version:

* Switch on SSL in JuypterHub (by removing the comments in the ssl settings in jupyterhub_config.py)
* Change `HOST_NAME`to `jellyfish.argo.grnet.gr` and `PORT_NAME` to `444` in docker-compose.yml
* Restart the service
* Check if all works on: https://jellyfish.argo.grnet.gr:444
* This also has to be adapted in the dashboard then! In the `POST` form that sends the user to the service!!