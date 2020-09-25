# WebODV Setup

WebODV needs the following items in the installation folder:

* data (ask Sebastian)
* odv_software (ask Sebastian)
* settings (from Github)
* settings/PKTenv (ask Sebastian, secret environment variables)
* docker-compose.yml (from https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/services/odv/docker-compose.yml)
* .env (should be available from Github)

There are some prerequisites in the folder structure above:

* Healthcheck folder (located at /opt/healthchecks for STFC installation)
* Security folder (located at /opt/security for STFC installation) 

# Instructions

The below instructions are that were used to setup ODV in STFC (Oxford installation)

## Create folder structure

The folder structure is open to individual setups, however, recommendation is to follow the below for consistency.

```
mkdir /opt/odv #Root folder for the entire setup
mkdir /opt/odv/certs #Folder holding all the certificates including, private key in 0400/0600 mode
mkdir /opt/odv/data #Folder holding all ODV_DATA.tgz files including ODV software, standard data etc
mkdir /opt/odv/HEALTH #Healthcheck folder
```

## Create docker network(s)

Each service module has it's own docker network.

```
docker create network vre_odv_p_extractor_network
docker create network vre_odv_o_extractor_network
docker create network vre_odv_p_explorer_network
docker create network vre_odv_o_explorer_network
```

## Healthcheck script

Drop in the healthcheck script in the HEALTH folder.

```
cd /opt/odv/HEALTH
wget https://raw.githubusercontent.com/SeaDataCloud/vre-config/master/common/healthcheck_nginx.sh
```

## Download the ODV Data folder

This tarball is pretty big - so, it will take a while to download and extract.

```
cd /opt/odv/data
wget <Data download location, contact Sebastian>
tar xf ODV_data.tgz
```

## Download and drop the necessary docker-compose files for installation

The docker-compose files and the settings for ODV service modules are located in the Github repository. There is no easy way of cloning/downloading just the necessary files. So, we will have to download the whole repository (quite small), move/locate the folders as needed and then, clean up. The below steps will do all of it - so, please follow.

### Get the zip downloaded
```
cd /opt/odv/
wget https://github.com/SeaDataCloud/vre-config/archive/master.zip
unzip master.zip
```

### Prepare folder structure
```
mkdir odv_p_extractor
mkdir odv_p_explorer
mkdir odv_o_extractor
mkdir odv_o_explorer
```

### Move things around
```
cp -R vre-config-master/services/odv/VRE_ODV_P_EXTRACTOR/* odv_p_extractor/
cp -R vre-config-master/services/odv/VRE_ODV_P_EXPLORER/* odv_p_explorer/
cp -R vre-config-master/services/odv/VRE_ODV_O_EXTRACTOR/* odv_o_extractor/
cp -R vre-config-master/services/odv/VRE_ODV_O_EXPLORER/* odv_o_explorer/
```
### Clean up
```
rm -rf vre-config-master
rm -f master.zip
```

## Configure ODV_P_EXTRACTOR
Now, we configure each service module separately. 

`
cd odv_p_extractor
`
Edit bind mounts for certificate and health folders.

```
