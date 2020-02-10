Synchronization service

# To be installed on the "master server" (where NextCloud runs)




# To be installed on the "remote server"


**Needed by (almost) all services, esp. ODV and DIVA (others will follow)**

* Create a linux user that will run the synchronisation. Ideally, use uid 1000, as Jupyter Notebooks and many other existing docker images run as uid 1000 by default. (If you do not use user 1000, you'll need some additional settings in the DIVA setup, described below).  We suggest the name `vre`.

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

* Notify the operator of the master node (running the dashboard), which username they should be using, and make sure their public key is allowed to login to the machine as that user (add the public key of the master node for login as this user)
* Ask the operator of the master node to test whether they can log in via ssh as this user from the master node (i.e. ssh port is open for the master node) via `ssh -i /path/to/ssh-key/on/master-node vre@the-service-node`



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

