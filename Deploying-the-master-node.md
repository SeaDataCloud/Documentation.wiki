Last changed: Merret, 2019-09-27

This is for the site that runs the VRE core services: Dashboard and NextCloud.

- ALL OF THIS IS WIP -

## Prerequisites:

* VM or server running Linux
* docker and docker-compose installed
* Hardware specs: [TODO]
* https certificate (not self-signed)
* Firewall: Ports 80, 443. Currently also 8000 for the Nextcloud, but this will be proxied in one of the next releases.
* The hostname vre.seadatanet.org should point to this (DNS alias? Redirect?)
* uids: The services run in containers as users 33 and 1000. If this is not convenient, you might think about mapping them (see https://docs.docker.com/engine/security/userns-remap/)

## Steps:

1. Dashboard and NextCloud

1.1. Deploying dashboard

1.1. Deploying NextCloud

* Make directory
* Add backup
* Add this dir to docker-compose.yml

2. Deploying the synchronization tool

* Create OpenSSH key pair to be used to log into the remote nodes
* Copy the public key to the remote nodes (ssh-keycopy ?)