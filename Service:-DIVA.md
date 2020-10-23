# DIVA service (GHER-ULiège)

(Last changed 20201023)

* Create home dir called `diva` (wherever you have your service directories, e.g. /root/diva)
* Download the docker-compose.yml, the jupyterhub_config.py and the environment file.
  * https://github.com/SeaDataCloud/vre-config/blob/master/services/diva/docker-compose.yml
  * https://github.com/SeaDataCloud/vre-config/blob/master/services/diva/jupyterhub_config.py
  * https://github.com/SeaDataCloud/vre-config/blob/master/services/diva/env-diva

```
mkdir /root/diva_normal
cd /root/diva_normal
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/diva/docker-compose.yml
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/diva/jupyterhub_config.py
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/diva/env-diva
mv env-diva .env
```

* Make some changes to the environment file:
  * Change the value of `ADMIN_PW` to some value of your choice (replace foo).
  * Change the value of `JUPYTERHUB_CRYPT_KEY` to the result of running `openssl rand -hex 32` (replace foo).
  * Change the value of `HOST_NAME` to the FQDM of the machine where diva will be reachable.
  * Other values _may_ have to change in case you use different paths than in this guide, e.g. `HOST_WHERE_ARE_USERDIRS` in case you don't have the NextCloud data in `/scratch/vre/sync_from_athens/nextcloud_data`, `USERDIR_TEMPLATE_HOST` in case you want to mount a subdirectory of the user directories in there, ...


```
openssl rand -hex 32
vi .env
```

**Docker-compose and JupyterHub config need no changes.** To be sure, make sure the URL used for authentication is included in the WHITELIST_AUTH env value in docker-compose.yml. In the jupyterhub_config.py, make sure that the section with ERDDAP-specific config, is excluded via `if False`.

* Pull the diva notebook image: 

```
docker pull abarth/divand-jupyter:2020-08-31T0716-501
```

* Start the service

```
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 -f
```

* Now deploy or restart the reverse proxy, without which the service cannot be reached from outside! See: https://github.com/SeaDataCloud/Documentation/wiki/Reverse-Proxy
* After every restart of erddap, make sure to restart the revproxy too!


```
cd /root/revproxy
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 -f
```

## Testing the deployment

* Hub must be healthy! That takes about a minute.

```
docker ps -a | grep erddap

```

* Can you login locally at https://bluewhale.dkrz.de/diva/locallogin, using any name, and the `ADMIN_PW` ? (In this case, no data is available)
* Can you login locally at https://bluewhale.dkrz.de/diva/locallogin, using an existing VRE name, and the `ADMIN_PW` ? (In this case, data should be availble)
* Next, try logging in from the dashboard. For this, there must be a form on the dashboard that sends the user to this instance via `POST`.
* A container called `diva-vre_xyzxyz` should be spawned, and be healthy soon too.


## Adding a VIP instance

Once you successfully deployed diva, do the same again for **VIP** DIVA, which provides more memory.

```
mkdir /root/diva_vip
cd /root/diva_vip
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/diva/docker-compose.yml.vip
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/diva/jupyterhub_config.py
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/diva/env-diva-vip
mv env-diva-vip .env
# same changes to .env!!
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 -f
```
