Which images are deployed where, and which features do they have?
Also note down which ones are compatible... Especially, which ones operate on the File System (Synchronization service is necessary!) and which ones use WebDAV, ...



## Dashboard

**Deployment status**

* Newest image: `registry-sdc.argo.grnet.gr/vre_dashboard:20200429-3`
* GRNET
* sdc-test: `registry-sdc.argo.grnet.gr/vre_dashboard:20200429-3`

**Deployment history**

* orca: `registry-sdc.argo.grnet.gr/vre_dashboard:20191011-1` (2019-10-23 to now)
* orca: No service for two days, because of a bug in docker (https://github.com/docker/for-linux/issues/643)
* orca: `registry-sdc.argo.grnet.gr/vre_dashboard:20191010-1` (same image as last, only name change `fba12002cb89`)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20191010-1` (2019-10-10 to 2019-10-21) (image digest `fba12002cb89`)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20191009-2` (exact dates unknown)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20190919-1` (exact dates unknown)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20190709-1` (exact dates unknown)
* orca: `registry-sdc.argo.grnet.gr/sdc_vre:20190617-1` (exact dates unknown, this might be the Oostende image)


**Image history**

* 20191011: `registry-sdc.argo.grnet.gr/vre_dashboard:20191106-1`: Full user name, Fileselector on Dashboard, service_auth function etc.
* 20191011: `registry-sdc.argo.grnet.gr/vre_dashboard:20191011-1`: With info about Marine-ID Registration
* 20191010: `registry-sdc.argo.grnet.gr/vre_dashboard:20191010-1`: Same image, just a name change
* 20191010: `registry-sdc.argo.grnet.gr/sdc_vre:20191010-1`: Removed new fileselector, email address as contact in nav bar, ...

## NextCloud

**Deployment status**

* Newest image: `registry-sdc.argo.grnet.gr/vre_nextcloud:20200426-1`
* GRNET: sdc-test: `registry-sdc.argo.grnet.gr/vre_nextcloud:20200426-1`


**Deployment history**

* Newest image: `registry-sdc.argo.grnet.gr/vre_nextcloud:20191106-1`
* Newest image: `registry-sdc.argo.grnet.gr/vre_nextcloud:20191010-1`
* orca: `registry-sdc.argo.grnet.gr/vre_nextcloud:20191010-1` (since 2019-10-23, when docker had crashed and I had to update everything)
* orca: `registry-sdc.argo.grnet.gr/vre_nextcloud:20191010-1` (since 2019-10-23, when docker had crashed and I had to update everything)
* orca: No service for two days, because of a bug in docker (https://github.com/docker/for-linux/issues/643)
* orca: `registry-sdc.argo.grnet.gr/vre_workspace:20191009-1` (from unknown to 2019-10-21)
* orca: `registry-sdc.argo.grnet.gr/vre_workspace:20190919-1` (exact dates unknown)
* orca: `registry-sdc.argo.grnet.gr/vre_workspace:20190709-1` (exact dates unknown, this was shortly after Oostende)

## Fileselector

**Deployment status**

* Newest image: `registry-sdc.argo.grnet.gr/vre_fileselector:20200424-4`
* GRNET: sdc-test: `registry-sdc.argo.grnet.gr/vre_fileselector:20200424-4`

**Deployment history**
Newest image: `registry-sdc.argo.grnet.gr/fileselector:20191206-1`: Added `forceScheme('https')`in Laravel. Now fileselector can run behing SSL proxy. ou need to set the env variable `FORCE_SCHEME: 'https'` for this. 

## ODV

**Deployment status **

**Deployment status**
* Newest image: `registry-sdc.argo.grnet.gr/vre_webodv:20200429-1`
* GRNET: sdc-test: `registry-sdc.argo.grnet.gr/vre_webodv:20200429-1`
* DKRZ: orca: `registry-sdc.argo.grnet.gr/vre_odv:20191011-1` (since 2019-10-23, when docker had crashed and I had to update everything)
* STFC: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190925-1` (I assume, as it is on the compose on the wiki! This image was used ince the beginning)

**Deployment history**

* orca: `registry-sdc.argo.grnet.gr/vre_odv:20191011-1` (2019-10-23 to now)
* orca: No service for two days, because of a bug in docker (https://github.com/docker/for-linux/issues/643)
* orca: `registry-sdc.argo.grnet.gr/vre_odv:20191010-1` (until 2019-10-21)
* GRNET: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190604-2` (until 2019-10-17)
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20191009-1`  (exact dates unknown), back to directly mounted NextCloud folder, I think!
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190925-1`  (exact dates unknown), use this with mounted local sync target!!
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190709-1`  (exact dates unknown)
* orca: `registry-sdc.argo.grnet.gr/webodv_qc_v2:20190617-2`  (exact dates unknown)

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