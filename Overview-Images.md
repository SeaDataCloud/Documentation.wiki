Which images are deployed where, and which features do they have?
Also note down which ones are compatible... Especially, which ones operate on the File System (Synchronization service is necessary!) and which ones use WebDAV, ...



## Dashboard

**Deployment status**

* Newest image: `registry-sdc.argo.grnet.gr/vre_dashboard:20191011-1`
* orca: `registry-sdc.argo.grnet.gr/vre_dashboard:20191011-1` (since 2019-10-23)
* GRNET

**Deployment history**

* orca: `registry-sdc.argo.grnet.gr/vre_dashboard:20191011-1` (2019-10-23 to now)
* orca: No service for two days, because of a bug in docker (https://github.com/docker/for-linux/issues/643)
* orca: `registry-sdc.argo.grnet.gr/vre_dashboard:20191010-1` (skipped?)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20191010-1` (xxx to now)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20191009-2` (xxx to xxx)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20190919-1` (xxx to xxx)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20190709-1` (xxx to xxx)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20190617-1` (xxx to xxx), this might be the Oostende image


**Image history**

* 20191011: `registry-sdc.argo.grnet.gr/vre_dashboard:20191011-1`: With info about Marine-ID Registration
* 20191010: `registry-sdc.argo.grnet.gr/vre_dashboard:20191010-1`: Same image, just a name change, I think
* 20191010: `registry-sdc.argo.grnet.gr/sdc_vre:20191010-1`: not sure what's the new feature here...

## NextCloud

**Deployment status**

* Newest image: `registry-sdc.argo.grnet.gr/vre_nextcloud:20191010-1`
* orca: `registry-sdc.argo.grnet.gr/vre_nextcloud:20191010-1` (since 2019-10-23, when docker had crashed and I had to update everything)
* GRNET: ???

**Deployment history**

* orca: `registry-sdc.argo.grnet.gr/vre_nextcloud:20191010-1` (since 2019-10-23, when docker had crashed and I had to update everything)
* orca: No service for two days, because of a bug in docker (https://github.com/docker/for-linux/issues/643)
* orca: `registry-sdc.argo.grnet.gr/vre_workspace:20191009-1` (xxx to 2019-10-21)
* orca: `registry-sdc.argo.grnet.gr/vre_workspace:20190919-1` (xxx to xxx)
* orca: `registry-sdc.argo.grnet.gr/vre_workspace:20190709-1` (xxx to xxx): This was shortly after Oostende


## ODV

**Deployment status **

* Newest image: `registry-sdc.argo.grnet.gr/vre_odv:20191011-1`
* orca: `registry-sdc.argo.grnet.gr/vre_odv:20191011-1` (since 2019-10-23)
* GRNET: `registry-sdc.argo.grnet.gr/vre_odv:20191010-1` (since 20191017)
* STFC: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190925-1` (I assume, as it is on the compose on the wiki! This image was used ince the beginning)

**Deployment history**

* orca: `registry-sdc.argo.grnet.gr/vre_odv:20191011-1` (2019-10-23 to now)
* orca: No service for two days, because of a bug in docker (https://github.com/docker/for-linux/issues/643)
* orca: `registry-sdc.argo.grnet.gr/vre_odv:20191010-1` (xxx to 2019-10-21)
* GRNET: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190604-2` (until 2019-10-17)
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20191009-1` (??? to ???), back to directly mounted NextCloud folder, I think!
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190925-1` (??? to ???), use this with mounted local sync target!!
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190709-1` (??? to ???)
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190617-2` (??? to ???)

**Image history**

* `registry-sdc.argo.grnet.gr/vre_odv:20191011-1` : Small bugfix
* `registry-sdc.argo.grnet.gr/vre_odv:20191010-1` : New naming scheme!
* `registry-sdc.argo.grnet.gr/webodv_qc_v2:...`

## DIVA

**Deployment status**

* Newest image:
* orca
* GRNET
* STFC

**Deployment history**

* ...

## ERDDAP

**Deployment status **

* Newest image:
* orca

**Deployment history**

* ...

## Visualisation by Deltares

**Deployment status **

* Newest image:
* orca

**Deployment history**

 * ...