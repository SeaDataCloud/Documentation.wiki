# How to deploy Deltares' Visualisation Service

## Basic Info

* Running jellyfish
* Runs behind nginx proxy (Fedor, Kostas)
* Login works with the dashboard (set up in nginx)
* What about the data mounts? Still has to be checked/tested.
* It ran fine as user `root`.
* WIP: Switched from root to some other user
* To be done: Documentation
* Then, Fedor will be working on the visualisations themselves, and will notify us whenever new images are ready to be deployed.
* Fedor also will ask whenever new data needs to be uploaded.
* It would be nice to have access to the log files via Elasticsearch etc...

## Nginx proxy (Fedor, Kostas)

## Data

The service needs some data mounted. Fedor provided it for download on 20200210 during our coding sprint in Athens. We downloaded it and added it to `` (link https://surfdrive.surf.nl/files/index.php/s/dZ1bI......./download)

## Deployment

## Maintenance

How to change the image:

```
cd /root/viz
vi docker-compose.yml
# Change the image name(s), then restart the service!
```

How to restart the service:

```
cd /root/viz
docker-compose down && docker-compose up -d && docker-compose logs --tail=100 - f
# (this command has a shortcut in ~/.bashrc, called "doco")
```