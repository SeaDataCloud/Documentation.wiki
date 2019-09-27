All services should run at each site. It is possible to deploy all of them on one huge server, or on several smaller servers. In the latter case, they should have fast access to some shared file system resource, e.g. NFS server or paralellel filesystem.



## Prerequisites

One large server:

* Hardware specs: TODO
* Running Linux

Several smaller servers:

* Hardware specs: TODO
* Access to a common file system (e.g. NFS, parallel filesystem ...)

In both cases:

* Install: docker, docker-compose
* Ports that need to be accessible to the world (later: towards the proxy)
* SSL certificates, not self-signed


## Steps

### Synchronization

* Create a linux user that will run the synchronisation, ideally uid 1000 (as DIVA etc. run as uid 1000)
* Install: unison version *2.40* (must be 2.40 to match the CentOS machines - if we have different versions, the sync will not work. If anyone volunteers to build a fresher version for CentOS 7, you're welcome!)
* Add the public key of the master node for login as this user
* Create a directory on the shared file system (readable+writable by this user) where the synchronizations will be written to.
* Make sure the user can log in via ssh from the master node (port 22, ...)

### DIVA service (GHER-ULiège)

* TODO

### ODV service (AWI)

* TODO

### ERDDAP subsetting service (IFREMER)

* TODO

### BioQC service (VLIZ)

* TODO

### Visualisation service (Deltares)

* TODO


## How to check if it was ok

* TODO