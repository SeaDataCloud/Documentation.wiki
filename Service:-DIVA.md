# DIVA service (GHER-ULiège)


* Create a home directory for DIVA, call it `vrediva`, and add the `docker-compose.yml` (https://github.com/SeaDataCloud/vre-config/blob/master/services/diva/docker-compose.yml), which needs to be adapted
* Also add the `jupyterhub_config.py` (https://github.com/SeaDataCloud/vre-config/blob/master/services/diva/jupyterhub_config.py), which also needs some adaptations.
* Pull the diva notebook image, using `docker pull abarth/divand-jupyterhub:latest` [TODO: Ideally we have a tag with a date, so we can control the update, and always know which image is running]. (Note, in case someone is confused: The image is called "divand-jupyterhub", but this image does not contain the actual hub, rather it contains the Notebook!)
* FOR TEST RUN: Create a directory called "johndoe_sync" inside your sync target directory (`/path/to/sync_target/`), place a few test files into it, and chown it all to 1000:100. (In the real setup, this folder will be created by the synchronization server, so the JupyterHub can relay on an existing directory).

Changes in the docker-compose.yml:

* FOR TEST RUN: Replace the JupyterHub image name by `registry-sdc.argo.grnet.gr/simple-jhub:20190917`
* Bind-mount the sync target directory (where the NextCloud data is synced to) to `usr/share/userdirectories/`, by adapting the path `/path/to/sync_target/` in the line `- /path/to/sync_target/:/usr/share/userdirectories/:rw` so it matches the path to the sync target on your machine.
* Bind-mount ssh key+cert into the container, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: `/path/to/ssl/certs/cert_and_chain.crt` and `/path/to/ssl/private/priv.key`.
* The cert_and_chain file should also contain the private key added to the top of the chain file.
* Run `openssl rand -hex 32`and use the value as the environment variable `JUYPTERHUB_CRYPT_KEY`, which is needed for the Authentication package (see https://jupyterhub.readthedocs.io/en/stable/reference/authenticators.html#authentication-state for more info).
* [TODO: Need to push the JHub image to registry!]

Changes in the jupyterhub_config.py:

* Bind-mount the user's sync folder. In the dict called `c.DockerSpawner.volumes`, adapt the path `/path/to/sync/target` so it matches the path to your sync target. Note that this **has** to be an absolute path, starting with `/` and not with `./`. Otherwise JupyterHub will fail to spawn a container (`docker.errors.APIError: 400 Client Error: Bad Request ("create ./xxx/xxx: "./xxx/xxx" includes invalid characters for a local volume name, only "[a-zA-Z0-9][a-zA-Z0-9_.-]" are allowed. If you intended to pass a host directory, use absolute path")`).
* FOR TEST RUN with DummyAuthenticator: Change the `c.JupyterHub.authenticator_class = 'webdavauthenticator.WebDAVAuthenticator'` to `c.JupyterHub.authenticator_class = 'dummyauthenticator.DummyAuthenticator'`, and add a line `c.DummyAuthenticator.password = "your-pw-of-choice"` (with a password of your choice here). 
* Add a secure password of your choice to `c.WebDAVAuthenticator.admin_pw = 'XXXXXXX'`, so you can test logging in locally without Marine-ID and WebDAV.
* Make sure the master server's FQDN is included in the `c.WebDAVAuthenticator.allowed_webdav_servers = ["https://bla", "https://foo"]`. TODO: Do that via an env!
* Do not adapt the paths to the SSL certs! (These are the paths inside the containers, so they are always the same)
* If you're not okay with running as 100 (e.g. because your synchronization is not run as user uid=1000, your synced data is not readable/writable by 1000, OR if you have other concerns about using uid 1000), you can change the UID under which DIVA runs, by adapting the "XXX" in line `c.DockerSpawner.environment = {'NB_UID' : 'xxx'}`. Make sure you uncomment that line, plus the line `#c.DockerSpawner.extra_create_kwargs = {'user' : '0'}`
* [TODO Forgot anything?]


Did we succeed?

* TEST RUN: Go to https://hour-host:80/ and try to login with username `johndoe` and the password you configured in `jupyterhub_config.py`. You should be able to login, and to view your created testfile.
DIVA:
* https://seahorse.org/ should show the JupyterHub login page. You should be able to login using a set of test credentials (you would have set the test credentials in jupyter-config.py)

