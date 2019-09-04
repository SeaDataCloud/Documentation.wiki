
Source code of building the docker container:
https://github.com/gher-ulg/DIVAnd-jupyterhub




Notes:
* cutomize the container name using [`name_template`](https://github.com/jupyterhub/dockerspawner/blob/9d4a35995d2c2dd992e070cc7ad260123308b606/dockerspawner/dockerspawner.py#L308)


Health checks:

```
curl https://hostname/hub/health
```

See https://jupyterhub.readthedocs.io/en/stable/changelog.html?highlight=health