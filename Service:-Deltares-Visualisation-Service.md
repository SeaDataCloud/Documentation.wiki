# How to deploy Deltares' Visualisation Service

## Basic Info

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