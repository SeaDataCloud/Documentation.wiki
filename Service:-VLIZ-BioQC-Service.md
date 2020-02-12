

## Basic info

Images:

* `registry-sdc.argo.grnet.gr/bioqc_rapp:20200212` (R App on port 8003)
* `registry-sdc.argo.grnet.gr/bioqc_apache:20200212`(Apache on port 8002)
* `registry-sdc.argo.grnet.gr/bioqc_php:20200212` (PHP, no port open to outside)

Mounts: 

* Mounts some service data provided by Filip, in `/home/vre/bioqc_servicedata/src/`
* Mounts some service db provided by Filip, in `/home/vre/bioqc_servicedata/src/sqlitedb/`
* Mounts the user's NextCloud data (`/home/vre/nextcloud_data/`) to `/jobs`, but currently there is permission issues


## How to restart it

```
cd /root/bioqc
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 - f
# (this command has a shortcut in ~/.bashrc, called "doco")
```