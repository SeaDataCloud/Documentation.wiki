* TO BE MOVED TO A PROPER REPO!


ODV

```
version: '3.3'

services:

  # PROXY:
  nginx:
    image: nginx
    restart: always
    volumes:
      - ./nginx_proxy.conf:/etc/nginx/conf.d/default.conf
      - ./healthcheck_nginx.sh:/bin/healthcheck.sh
      - /path/to/ssl/certs/cert_and_chain.crt:/etc/ssl/certs/myhost.crt:ro
      - /path/to/ssl/private/prov.key:/etc/ssl/private/myhost.key:ro
    ports:
      - "8191:443"
    networks:
      - vre
    depends_on:
      - webodv
    healthcheck:
      test: ["CMD", "/bin/healthcheck.sh"]
      interval: 60s
      timeout: 30s
      retries: 5

  webodv:
   image: registry-sdc.argo.grnet.gr/webodv_qc_v2:20190925-1
   restart: always
   depends_on:
    - db_odv
   ports:
    - "80"
   volumes:
     # Data volume: This contains read-only ODV data.
     # Note: ODV data must be directly in this, not additional directory!
     - /path/to/static_data/data_for_ODV/extractor/ODV_Data:/var/www/html/ODV_Data:ro
     - /path/to/static_data/data_for_ODV/basemaps/ODV:/root/ODV:rw
     - /path/to/sync_target/:/var/www/html/webodv/storage/app/nc/:rw
   networks:
    - vre
   environment:
    # 1. Does the service run behind a reverse proxy?
    # If , makes sure that the FORCE_ROOT_URL is used in all HTML links,
    # HTML forms etc. (served by Laravel) if service runs behind a
    # reverse proxy, i.e. forceRootUrl() is enforced in Laravel.
    # Please use 1 for true and 0 for false!
    REVERSE_PROXY: 1 # 1=true!
    #
    # 2. This URL is used in HTML links, HTML forms etc. (served by
    # Laravel) if service runs behind a reverse proxy, i.e. forceRootUrl()
    # is enforced in Laravel.
    # Please include the protocol, i.e. "https://".
    # Note: Only used if REVERSE_PROXY is true.
    FORCE_ROOT_URL: 'https://xxxxx.xxx.xx:8191'
    # 
    # 3. This makes sure that https is used in HTML links, HTML forms etc.
    # (served by Laravel) if service runs behind a reverse proxy, i.e.
    # forceScheme() is enforced in Laravel.
    # Note: Only used if REVERSE_PROXY is true.
    FORCE_SCHEME: 'https'
   labels:
     - "webODV in VRE"
   healthcheck:
    test: ["CMD", "curl", "-f", "http://localhost:80/sdc"]
    interval: 60s
    timeout: 30s
    retries: 5

  db_odv:
   image: mysql/mysql-server:8.0.0
   restart: always
   environment:
    MYSQL_ROOT_PASSWORD: XXXX  # please adapt!
    MYSQL_DATABASE: XXXXX      # please adapt!
    MYSQL_USER: XXXX           # please adapt!
    MYSQL_PASSWORD: XXXXX      # please adapt!
   networks:
    - vre
   volumes:
    - ./mysql_resources/docker-entrypoint-initdb.d:/docker-entrypoint-initdb.d
   healthcheck:
    test: "/usr/bin/mysql --user=XXXXX --password=XXXXX --silent --execute \"SELECT 1;\"" #please adapt!
    interval: 30s
    timeout: 10s
    retries: 5

networks:
  vre:
    external: true


```



DIVA

```
version: '3.3'

# Note that for Authentication using WebDAV, this host must
# be set as a "trusted domain" on the NextCloud instance!

services:
  hub:
   image: registry-sdc.argo.grnet.gr/vre-jhub:20190923 # TODO
   restart: always
   ports:
    - 443:8000
   volumes:
     # Docker socket is necessary to spawn notebooks:
     - /var/run/docker.sock:/var/run/docker.sock
     # Config:
     - ./jupyterhub_config.py:/srv/jupyterhub/jupyterhub_config.py
     # SSL certs:
     - /path/to/ssl/certs/cert_and_chain.pem:/srv/jupyterhub/ssl/certs/myhost_cert_and_chain.crt:rw
     - /path/to/ssl/private/priv.key:/srv/jupyterhub/ssl/private/myhost.key:rw
     # Where nextcloud is synced to:
     - /path/to/sync_target/:/usr/share/userdirectories/:rw
   networks:
     - vre
   environment:
      DOCKER_JUPYTER_IMAGE: abarth/divand-jupyterhub:latest
      DOCKER_NETWORK_NAME: vre
      HUB_IP: hub # this is this service's name!
      JUPYTERHUB_CRYPT_KEY: "xxx"
   labels:
    - "JupyterHub for DIVA"

# Using an external network, because we need to pass the network name to the
# docker spawner, and if we use an internal one, its name will be prefixed by the
# compose stack's name.
networks:
  vre:
    external: true

```




Synchronizer

```

version: '3.3'

services:
  syncer:
   image: registry-sdc.argo.grnet.gr/syncer:20190930-orca
   restart: always
   ports:
    - 5000:5000
   volumes:
     # Source directory:
     # Must be readable by the user who runs the syncer (33 or 999):
     - /path/to/nextcloud_data/:/srv/syncer/source/
     # Target directory: Only if local syncing is being used!
     # I assume this must also be writeable by the same
     - /path/to/localsync/nextcloud_data/:/srv/syncer/localtarget/
     # Public key to be used for logging in to the remote hosts:
     - ./KEYS/vre-rsync-key:/srv/syncer/KEYS/privkey:ro
     # File containing the info about the remote hosts
     - ./remotehosts.json:/srv/syncer/remotehosts.json:ro
     # SSL certs:
     - /path/to/ssl/certs/cert_and_chain.pem:/srv/jupyterhub/ssl/certs/myhost_cert_and_chain.crt:rw
     - /path/to/ssl/private/priv.key:/srv/jupyterhub/ssl/private/myhost.key:rw
   environment:
      LOCAL_SUBDIR: 'files/Work/'
      HOST: 'manatee'
      LOCAL_URL_FOR_FORM: 'manatee.abc.org' # Probably not needed anymore!
      WHITELIST_SERVERS: 'seahorse.abc.org,seagull.xyz.org,dolphin.abc.org'
   labels:
    - "Synchronization using rsync or unison."
   networks:
      - vre

networks:
  vre
    external: true

```



Dashboard, NextCloud, ...:


```

version: '3.3'

services:

  #############
  ### mysql ###
  #############
  db:
   image: mysql/mysql-server:8.0.0
   restart: always
   volumes:
    - /path/to/mysql_data/dir:/var/lib/mysql/:rw
    - ./mysql_resources/docker-entrypoint-initdb.d:/docker-entrypoint-initdb.d
   environment:
    MYSQL_ROOT_PASSWORD: xxx
    MYSQL_DATABASE: xxx
    MYSQL_USER: xxx
    MYSQL_PASSWORD: xxx
   networks:
    - vre

  #################
  ### VRE entry ###
  #################
  dashboard:
   image: registry-sdc.argo.grnet.gr/sdc_vre:20190919-1
   restart: always
   depends_on:
    - db
   ports:
    - "80" # Should run on http, no SSL, only locally, no port exposed to outside - SSL is done by reverse proxy!
   networks:
    - vre
   environment:
    REVERSE_PROXY: 1
    VRE_SERVICES: extractor,import,qc,kill_wsodv,diva,viz,erddap
    NUM_DISTR: 1
    #
    # 1. Where odv can reach nextcloud over WebDAV from inside the ODV container
    # Use http://workspace... if both containers are in same docker-network
    # Use https://<server> if nextcloud runs somewhere outside
    NEXTCLOUD_URL_SAMEHOST: http://workspace/remote.php/webdav/
    NEXTCLOUD_URL: https://manatee.abc.org/remote.php/webdav/
    # 
    # 2. Where the VRE tells Unity/B2ACCESS to call us back during authentication
    UNITY_REDIRECT: https://manatee.abc.org/vre_login/unity/callback
    # 
    # 3. Where the VRE can reach the nextcloud (via SSH) to create a user during
    # registration (both local registration and Marine-ID authentication)
    NEXTCLOUD_SSH: workspace # must be the name of the service!
    # 
    # 4. URLs of the VRE services
    # Must be reachable from the client, as they are integrated using iframes
    # Can be comma-separated lists
    workspace: https://manatee.abc.org:8001/index.php/apps/loginviapost/login
    diva: https://dolphin.abc.org:8000,https://seagull.xyz.org:8000
    import: https://seahorse.abc.org:8191/import_service_init,https://seagull.xyz.org:8191/import_service_init
    extractor: https://seahorse.abc.org:8191/sdc,https://seagull.xyz.org:8191/sdc
    qc: https://seahorse.abc.org:8191/quality_control_start,https://seagull.xyz.org:8191/quality_control_start
    viz: https://seahorse.abc.org:8003,https://seagull.xyz.org:8003
    kill_wsodv: https://seahorse.abc.org:8191/kill_wsodv,https://seagull.xyz.org:8191/kill_wsodv
    erddap: http://seahorse.abc.org:8002/erddap,http://seagull.xyz.org:8002/erddap
    # 
    # 5. Does the service run behind a reverse proxy?
    # If , makes sure that the FORCE_ROOT_URL is used in all HTML links,
    # HTML forms etc. (served by Laravel) if service runs behind a
    # reverse proxy, i.e. forceRootUrl() is enforced in Laravel.
    # Please use 1 for true and 0 for false!
    REVERSE_PROXY: 1 # 1=true!
    #
    # 6. This URL is used in HTML links, HTML forms etc. (served by
    # Laravel) if service runs behind a reverse proxy, i.e. forceRootUrl()
    # is enforced in Laravel.
    # Please include the protocol, i.e. "https://".
    # Note: Only used if REVERSE_PROXY is true.
    FORCE_ROOT_URL: 'https://manatee.abc.org'
    # 
    # 7. This makes sure that https is used in HTML links, HTML forms etc.
    # (served by Laravel) if service runs behind a reverse proxy, i.e.
    # forceScheme() is enforced in Laravel.
    # Note: Only used if REVERSE_PROXY is true.
    FORCE_SCHEME: 'https'
    # 8. JupyterHub... Not used anymore...??
    DIVA_HUB_KEY: 'xxx'
    #
   labels:
    - vre

  #############
  ### nginx ###
  #############
  proxy_for_dashboard:
    image: nginx
    restart: always
    volumes:
      - ./nginx_dashboard.conf:/etc/nginx/conf.d/default.conf
      - ../HEALTH/healthcheck_nginx.sh:/bin/healthcheck.sh
      - /path/to/ssl/certs/cert_and_chain.crt:/etc/ssl/certs/myhost.crt:ro
      - /path/to/ssl/private/priv.key:/etc/ssl/private/myhost.key:ro
    ports:
      - "443:443"
      - "80:80"
    networks:
      - vre
    depends_on:
      - dashboard
    healthcheck:
      test: ["CMD", "/bin/healthcheck.sh"]
      interval: 60s
      timeout: 30s
      retries: 5

  #################
  ### nextcloud ###
  #################

  # POST-OSTENDE: 20190929

  workspace:
   image: registry-sdc.argo.grnet.gr/vre_workspace:20190919-1
   volumes:
     - /path/to/nextcloud_data:/var/www/html/data:rw
   restart: always
   ports:
     - "81:80"
   networks:
     - vre
   environment:
    # Make sure that dashboard is allowed to access nextcloud:
    trusted_domains: 'manatee.abc.org'
    # Make sure that the automatic detection of hostnames for redirects
    # (done by nextcloud) works also if nextcloud runs behing a reverse proxy.
    # Please see: https://github.com/nextcloud/server/blob/master/config/config.sample.php#L436
    overwritehost: 'manatee.abc.org:8001'
    overwriteprotocol: 'https'

  #############
  ### nginx ###
  #############
  proxy_for_workspace:
    image: nginx
    restart: always
    volumes:
      - ./nginx_workspace.conf:/etc/nginx/conf.d/default.conf
      - ../HEALTH/healthcheck_nginx.sh:/bin/healthcheck.sh
      - /path/to/ssl/certs/cert_and_chain.crt:/etc/ssl/certs/myhost.crt:ro
      - /path/to/ssl/private/priv.key:/etc/ssl/private/myhost.key:ro
    ports:
      - "8001:443"
    networks:
      - vre
    depends_on:
      - workspace
    healthcheck:
      test: ["CMD", "/bin/healthcheck.sh"]
      interval: 60s
      timeout: 30s
      retries: 5

networks:
  vre:


```
