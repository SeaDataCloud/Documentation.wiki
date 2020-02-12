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


How to start the service:

```
cd /root/erddap
docker-compose up
```
