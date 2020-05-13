Get started...

```
mkdir logshipping
cd logshipping/

docker pull docker.elastic.co/elasticsearch/elasticsearch:7.6.2
docker pull docker.elastic.co/beats/filebeat:7.6.2

```

Set up Filebeat:
```
mkdir logreader
cd logreader
vi filebeat.yml
vi docker-compose.yml
```


Set up ElasticSearch with an nginx proxy that does HTTP Basic auth:
```
cd ../
mkdir logstore
cd logstore
mkdir elasticdata
chown 1000:1000 elasticdata
vi docker-compose.yml
vi nginx.conf
```