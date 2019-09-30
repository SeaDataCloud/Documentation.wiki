WIP!!!

# Guidelines for service development

Things to cover:

* uid, gid
* docker repo

## SeaDataCloud Docker Registry at GRNET

```
docker build -t <yourservice>:2019xxyy .
docker build -t registry-sdc.argo.grnet.gr/<yourservice>:2019xxyy .
docker push registry-sdc.argo.grnet.gr/<yourservice>:2019xxyy
# this requires docker login!
```
