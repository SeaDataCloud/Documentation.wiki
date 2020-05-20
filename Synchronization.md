# Install synchronization service

The synchronization service copies the data from NextCloud to the processing machines and back, using unison. If this machine also runs processing services (not just dashboard and nextcloud), the synchronization has to be done with a local directory too. In that case follow the steps for local sync in addition to the rest.

The remote nodes are all machines on which processing services are run. (TODO: If some sites have several processing nodes which share one file system, possible only one of these should be used for syncing - but this has to be tested with Sebastian, as I am not sure how the dashboard figures out where to sync to, right now).


## Steps on "master server"

**This part is to be installed on the "master server" (where NextCloud runs).** Another section below has to be installed on the remote server(s).

### Home directory for syncer service

We assume that you deploy the services in `/opt`. In Athens, we use `/root`.

* Create a home directory for this service.
* Add the docker-compose (https://github.com/SeaDataCloud/vre-config/blob/master/services/synchronizer/docker-compose.yml) into it
* Add the config file about the remote hosts (https://github.com/SeaDataCloud/vre-config/blob/master/services/synchronizer/remotehosts.json)

```
# We assume the services run in /opt
mkdir /opt/syncer    # Athens: /root/syncerhome

cd /opt/syncer 
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/synchronizer/docker-compose.yml
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/synchronizer/remotehosts.json
```

### Unison directory

This will contain the unison archive files, as they need to be persisted and should not be gone if a container has to be recreated.

* Create a directory `.unison`.
* Chown it. 

```
mkdir /root/syncer/.unison
chown 33:33 /root/syncer/.unison
```

### SSH key for Unison

Unison needs to login to the remote servers via SSH to copy files to/from there.

* Create OpenSSH key pair (to be used by unison to log via SSH into the remote nodes).
* Make sure the private key has only permissions by the user themselves (`0400` or `0600`), otherwise SSH will complain --> seems to be ok by default.
* Copy the public key to the remote nodes.
* Check that you can ssh-login to those nodes by using that key. (The service node operators should tell you the username which you should use to login, probably `vre`). 

```
ssh-keygen -t rsa -b 2048 -f vre-sync-key
ssh-copy-id -i ./vre-rsync-key vre@<remotehost>

# to test:
#ssh -i /path/to/vre-ssh-key vre@the-service-node
#exit
```

### Future: All To Be Run As 1000! (ignore for now)

* NOT YET Create user 1000 and group 100.
* NOT YET WIP Possibly set a password for user vre (to enable `ssh-keycopy`)

```
# NOT YET
#sudo groupadd -g 100 vre
#sudo useradd -u 1000 -m vre -g vre
## or: sudo useradd -u 1000 -m vre -g 100
#chown 1000:100 /root/syncer/.unison
```

### Configure syncer

Adapt the `remotehosts.json` file to contain each service node that needs to receive user data:

* `<remoteserver>`: This is the host name, not the FQDN (e.g. "seahorse"). This will be used 
* domain: This is the rest of the FQDN (e.g. "argo.grnet.gr")
* user: The name of the user that runs the services on the remote server to which you want to sync (might be `vre`, but ask the admin of the remote server).
* dir: Directory where synced data should be stored to on the remote server.

Changes to `docker-compose.yml`:

* Bind-mount the nextcloud data to `/srv/syncer/source/`, by adapting the path "/path/to/nextcloud_data" so it matches the path to the NextCloud data on your machine.
* Bind mount `.unison` to `/var/www/.uninson`
* Bind-mount ssh keys into the container in docker-compose.yml, by replacing each occurrence of these paths so they match the paths to the SSL certs on your machine: "/path/to/ssl/certs/cert_and_chain.crt" and "/path/to/ssl/private/priv.key".
* Bind-mount the ssh private key (with which you can ssh-login to the service machines) to "/srv/syncer/KEYS/privkey", by adapting the path "./KEYS/vre-rsync-key" so it points to your private key on your system.
* Adapt the env variable `HOST=manatee` to point to your own host (so that the service knows when to do a local sync)
* Adapt the env variable `LOCAL_URL_FOR_FORM`: No longer needed, this was for testing using an actual form...
* Adapt the env variable `WHITELIST_SERVERS`: Add all the server to which data must be synced, as comma-separated list without spaces.

In case local sync is used:

* Create a directory that serves as local sync target: The data will be copied here, used by the processing services here (i.e. read and written by DIVA, ODV, whatever runs on the machine).
* In the docker-compose, bind-mount the local synchronization target directory to `/srv/syncer/localtarget/` by adapting "/path/to/localsync/nextcloud_data/" so it points to your local sync target folder.
* The `HOST` variable in the docker-compose is important, so that the service knows when a sync is a local sync, so that it does not try connecting via SSH!
* Installing unison or rsync is _NOT_ needed, as the sync happens entirely inside the container.



## Steps on "remote server(s)"

**This part is to be installed on the "remote server"** (where the services run, and do not have access to the NextCloud data directly or via NFS). It is needed by (almost) all services, esp. ODV and DIVA (others will follow).

The syncer will run as a linux user that will run the synchronisation. Ideally, use uid 1000, as Jupyter Notebooks and many other existing docker images run as uid 1000 by default. (If you do not use user 1000, you'll need some additional settings in the DIVA setup, described below).  We suggest the name `vre`.

### Unison linux user

* Create a linux user
* Allow this user to login via SSH (in `access.conf`)
* Probably need to open port 22 for this.

```
# Suggestion (TODO: TO BE TESTED):
sudo groupadd -g 100 vre
sudo useradd -u 1000 -m vre -g vre

# Set a password (needed for ssh login later):
sudo passwd vre # type password for the user, twice!

# Possibly need to enable ssh for this user here:
vi /etc/security/access.conf
```

What to change in `/etc/security/access.conf`:  Add the line `+ : vre : ALL` **before (!!!)** this line: `- : ALL : ALL`

* Notify the operator of the master node (running the dashboard), which username they should be using, and make sure their public key is allowed to login to the machine as that user (add the public key of the master node for login as this user)
* Ask the operator of the master node to test whether they can log in via ssh as this user from the master node (i.e. ssh port is open for the master node).

### Install unison

* **Install unison version 2.40 (!)** (must be 2.40 to match the CentOS machines - if we have different versions, the sync will not work. If anyone volunteers to build a fresher version for CentOS 7, you're welcome!)
* Create a directory on the (shared) file system (readable+writable by this user) where the synchronizations will be written to. We will refer to this directory as the local `SYNC_TARGET`
```
# suggested directory:
SYNC_TARGET="/srv/seadata/vre/sync"
mkdir "/srv/seadata/vre/sync"
# TODO: Maybe /var/seadata/vre might be better?
# TODO: If a mounted NFS is used, this will be /mnt/something?
# TODO: Any chowning, chmoding needed?
```





Note:

If during your tests, you accidentally delete the data on the "target", you will get the error `The root of one of the replicas has been completely emptied. Unison may delete everything in the other replica` when you try the next synchronization.

You can repair this easily:

* Run a one-directional synchronization (rsync) to restore the data.
* Then retry the bi-directional synchronization (unsion) to check if it worked fine, and to make sure the unison-archive-files are up to date.

See:

```

# Try syncing and run into conflict/error:
wget -O- http://orca.dkrz.de:5000/sync/bidirectional/dkrz/bluewhale/fritz/conflict/prefer_newer
# HTTP request sent, awaiting response... 500 INTERNAL SERVER ERROR

# Log output:
syncer_1  | 2019-12-11 11:42:06,816 - synchronizer - WARNING - FAIL: a fatal error occurred, or the execution was interrupted.
syncer_1  | 2019-12-11 11:42:06,817 - synchronizer - ERROR - Syncing failed: Contacting server... Connected [//xxx/fritz/files/Work -> //bluewhale.dkrz.de//xxx/sync_target/fritz_sync] Looking for changes   Waiting for changes from server Reconciling changes The root of one of the replicas has been completely emptied. Unison may delete everything in the other replica.  (Set the  'confirmbigdel' preference to false to disable this check.)  

# Run one-directional sync to bring data back:
wget -O- http://orca.dkrz.de:5000/sync/to_remote/dkrz/bluewhale/fritz/execute
# HTTP request sent, awaiting response... 200 OK

# See that data is back:
# on target server:
sudo ls -lpah /xxx/sync_target/fritz_sync
total 20K
drwxr-xr-x. 2 vre vre 123 Dec 11 12:44 ./
drwxr-xr-x. 3 vre vre  24 Dec 11 12:43 ../
-rw-r--r--. 1 vre vre  27 Dec 10 18:09 MYTESTFILE_src_51.txt
-rw-r--r--. 1 vre vre  27 Dec 10 18:09 MYTESTFILE_tgt_92.txt

# Run bidirectional sync to check if it worked (and to make sure archive files are ok):
wget -O- http://orca.dkrz.de:5000/sync/bidirectional/dkrz/bluewhale/fritz/conflict/prefer_newer
# HTTP request sent, awaiting response... 200 OK

# Yeah!

```

# Troubleshooting / Maintenance

## Checkout logs

```
docker logs syncerhome_syncer_1
```

## Possible errors

* Often, root-owned test files cause a `http 500` Internal Server Error

## How to redeploy the syncer

```
# development on local laptop
cd /home/merret/work/githubrepos/VRE/vre-data-synchronization-tool
# do stuff
# commit
```

Make sure to adapt the `FROM` statement in `Dockerfile_2_nginx_uwsgi`, so the correct base image gets used:

```
# on local laptop
# adapt FROM statement to use today's image tag
vi Dockerfile_2_nginx_uwsgi 

# ideally also adapt the docker image tag in build instructions at the
# bottom of these two:
vi Dockerfile_1_flask_only
vi Dockerfile_2_nginx_uwsgi

git push origin
```

I build my images on bluewhale server:

```
# on bluewhale
cd /home/dkrz/k204208/STACKS/BUILD_IMAGES/SYNCER/vre-data-synchronization-tool
git pull
```

These are the build instructions:
```
TAG='xxx-as33' # e.g. 20200428-as33
docker build --file Dockerfile_1_flask_only -t syncer_flask:${TAG} .

# When you have build a new image of the syncer_flask, then adapt the
# FROM statement in the Dockerfile_2_nginx_uwsgi, and build a new one:
vi Dockerfile_2_nginx_uwsgi
docker build --file Dockerfile_2_nginx_uwsgi -t registry-sdc.argo.grnet.gr/syncer_wsgi:${TAG} .
docker push registry-sdc.argo.grnet.gr/syncer_wsgi:${TAG}
```

Now pull on the server where it runs (sdc-test.argo.grnet.gr):
```
# on sdc-test
docker pull registry-sdc.argo.grnet.gr/syncer_wsgi:XXXX
cd /root/syncerhome
vi docker-compose.yml # adapt tag

```
Now remove unison archive files **on remote**

```
# on bluewhale
sudo su - vre
ls -lpah /home/vre/.unison
rm -rf /home/vre/.unison/*
ls -lpah /home/vre/.unison
```

Then restart it:
```
# on sdc-test
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 -f
```

## How to reset the sync

*"It is safe to “brainwash” Unison by deleting its archive files on both replicas. The next time it runs, it will assume that all the files it sees in the replicas are new."* [https://www.cis.upenn.edu/~bcpierce/unison/download/releases/stable/unison-manual.html]

* Delete .unison files on remote (in the `HOME` of the user who runs unison there)
* Delete .unison files on syncer (inside its container - this step can be omitted if you remove and redeploy the syncer) - note that we now bind-mount these, so no need to go into the container to delete them!

When to do this?

* WIP

What is the behaviour in next sync?

* I assume it will send all files from A to B, and all from B to A, and for those that exist in both places, it will take the newer one or whichever preference is specified.

```
# on bluewhale
sudo su - vre
ls -lpah /home/vre/.unison
rm -rf /home/vre/.unison/*
ls -lpah /home/vre/.unison
```

Then the syncer

```
docker exec -it syncerhome_syncer_1 /bin/bash
ls -lpah /var/www/.unison
rm -rf /var/www/.unison/*
l/s -lpah /var/www/.unison
```


## How to test the sync

```
# on sdc-test
echo "blabla" > /nfs-export/vre_xxxmarineidxxxx/files/TESTFILE_SYNC_CENTRAL.txt
```

```
# on bluewhale
echo "blabla" > /.../sync_from_athens/nextcloud_data/vre_xxxmarineidxxxx/files/TESTFILE_SYNC_REMOTE.txt
```

Now in the GUI

* To to private workspace
* Maybe also create a test file here
* Click sync
* Go out and back in

How to check?

Do you see all the files...

* In the GUI?
* On bluewhale? `ls -lpah /.../sync_from_athens/nextcloud_data/vre_xxxmarineidxxxx/files/`
* On sdc-test? `ls -lpah /nfs-export/vre_xxxmarineidxxxx/files/`


## How to run a test

```
docker exec -it syncerhome_syncer_1 /bin/bash
pip install requests --user
python
import requests
username='vre_pillepalle' #  username='all_users'
resp = requests.post('http://syncer_proxy/sync/bidirectional/', data=dict(site='hamburg', host='bluewhale', username=username))
resp
resp.content
```