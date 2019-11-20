# Where is the VRE deployed?

## Current operational system: Orca

It is not a distributed system. All services run on the same machine, data is shared locally via File System.

## Current test system (WIP)

GRNET, STFC

Planned state:

* Dashboard and Nextcloud on dashboard.argo.grnet.gr
* ODV on sdc-test.argo.grnet.gr
* ERDDAP and Deltares on XYZ
* DIVA on XYZ


VMS:

**dashboard.argo.grnet.gr** / **snf-8004.ok-kno.grnetcloud.net**: Runs early versions on dashboard.

```
[root@snf-8004 ~]# docker ps -a
CONTAINER ID        IMAGE                                                 COMMAND                  CREATED             STATUS                    PORTS                                      NAMES
977f0feb7de2        registry-sdc.argo.grnet.gr/sdc_vre:20190617-1         "/bin/sh -c /var/w..."   4 months ago        Up 4 months               0.0.0.0:32801->80/tcp                      proxy_all_dashboard_1
794134ae95ed        registry-sdc.argo.grnet.gr/vre_workspace:20190617-1   "/entrypoint.sh ap..."   4 months ago        Up 4 months               0.0.0.0:81->80/tcp                         proxy_all_workspace_1
87243f57f4ec        nginx                                                 "nginx -g 'daemon ..."   4 months ago        Up 4 months (unhealthy)   0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   proxy_all_proxy_1
c0dfe04edb1e        mysql/mysql-server:8.0.0                              "/entrypoint.sh my..."   4 months ago        Up 4 months               3306/tcp, 33060/tcp                        proxy_all_db_1

```


**sdc-test.argo.grnet.gr** / **snf-9098.ok-kno.grnetcloud.net**:

```
[root@snf-9098 ~]# docker ps -a
CONTAINER ID        IMAGE                                                 COMMAND                  CREATED             STATUS                      PORTS                                      NAMES
c48de3610d3d        nginx                                                 "nginx -g 'daemon ..."   4 weeks ago         Up 20 minutes (unhealthy)   0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   vre_services_proxy_for_dashboard_1
2f3e1b67833e        nginx                                                 "nginx -g 'daemon ..."   4 weeks ago         Up 21 minutes (unhealthy)   80/tcp, 0.0.0.0:8001->443/tcp              vre_services_proxy_for_workspace_1
f54799aa7593        registry-sdc.argo.grnet.gr/sdc_vre:20190919-1         "/bin/sh -c /var/w..."   4 weeks ago         Up 21 minutes               0.0.0.0:32773->80/tcp                      vre_services_dashboard_1
aa35610fc391        registry-sdc.argo.grnet.gr/vre_workspace:20190919-1   "/entrypoint.sh ap..."   4 weeks ago         Up 21 minutes               0.0.0.0:81->80/tcp                         vre_services_workspace_1
652d89cc93ff        mysql/mysql-server:8.0.0                              "/entrypoint.sh my..."   4 weeks ago         Up 21 minutes               3306/tcp, 33060/tcp                        vre_services_db_1
```






