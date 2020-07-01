# File selector service

OUTDATED : WORK IN PROGRESS, WE ARE MOVING THIS BEHIND A PROXY!
OUTDATED 
OUTDATED 
OUTDATED 
OUTDATED 

**To be deployed on master-node, or on service-node?? On each service node?? On each service node, I think.**

* Create a home directory for the fileselector, call it `fileselector`. Cd into it and add the following files:
* docker-compose.yml (https://github.com/SeaDataCloud/vre-config/blob/master/services/fileselector/docker-compose.yml)
* nginx_fileselector.conf (https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/fileselector/nginx_fileselector.conf)

**Changes to the docker-compose.yml**

* In case your local `SYNC_TARGET` path is not `/srv/seadata/vre/sync`, adapt it in the `volumes` section, by adapting the left part of this line, to point to your `SYNC_TARGET`: `    - /srv/seadata/vre/sync:/var/www/html/fileselector/storage/app/data`
* Adapt the dashboard url, by adapting the line `dashboard_url: https://manatee.org`, so that the fileselector can request the dashboard. This url depends probably on the location of the fileselector, if it is together with the dashboard on a machine, or if it is on another machine than the dashboard:

  * If dashboard and fileselector are **not** on the same machine: Use the FQDN of the dashboard, and https (to be tested): `https://manatee.org` (replace manatee.org by the FQDN of the master node).
  * If dashboard and fileselector **are** on the same machine: Use `http://dashboard`, as they are connected to the same docker network.
* If your docker network is not called `vre`, please adapt it (i.e. the section `networks:   sdcvre_vre-dev:`).
* Bind-mount ssh keys into the proxy container, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "/path/to/ssl/certs/cert_and_chain.crt" and "/path/to/ssl/private/priv.key".
* Download the nginx healthcheck file (from https://github.com/SeaDataCloud/vre-config/blob/master/common/healthcheck_nginx.sh) and make sure it is executable (chmod 754 healthcheck_nginx.sh). This file might potentially be used by other services too, so you could save it either to the service's home directory, or to a common location. (If you deployed ODV already, the healthcheck file should be sitting somewhere already).
* Bind mount the nginx health check script into the proxy container, by replacing the path `../HEALTH/healthcheck_nginx.sh` to the path of the healthcheck script on your machine. 


**Changes to the nginx_fileselector.conf**

* Change all occurrences of `seagull.org` to your server's FQDN (where this service is running). This makes sure that cookies and redirects use the correct URL, as the server itself inside the container behind the proxy is not aware of its own URL.
* Any other? I think that's all?

The file selector should now be available using https on port 7788 (where a nginx proxy listens and does the SSL termination for the actual file selector that does not listen on any port outside).
