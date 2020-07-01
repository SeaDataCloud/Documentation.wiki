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

### Dashboard and Workspace

See https://github.com/SeaDataCloud/Documentation/wiki/Service:-Dashboard-and-Workspace

### Synchronization service

See https://github.com/SeaDataCloud/Documentation/wiki/Synchronization

### ODV

See where?

### Log shipping

See https://github.com/SeaDataCloud/Documentation/wiki/Log-Shipping

### File selector

See https://github.com/SeaDataCloud/Documentation/wiki/Service:-Fileselector



