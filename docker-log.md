### container logging
run docker container with MySQL this used -d because in case of MySQL use foreground application so -d was used to run in backgournd.
```
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=1234 mysql:5.7
```

to check standard output put below commed
```
docker logs mysql
```

see just last 2 row
```
 docker logs --tail 2 mysql
```
check log after specific date
```
 docker logs --since 147432929 mysql
```

-t : with timestamp - f : realtime string
```
docker logs -f -t mysql
```

print comment in docker with -it
```
docker -i -t --name logstart ubuntu:14.04
echo test!

docker logs logstart
// can check the commend which used in logstart docker
```

log file 
```
cat /var/lib/docker/containers/${CONTAINER_ID}/${CONTAINER_ID}-json.log
```

limit max file size
```
docker run -it --log-opt max-size=10k --log-opt max-file=3 --name log-test ubuntu:14.04
```

### fluentd logging
this is the open source tool to save and collect logs.and this can also save the logs to aws s3, HDFS, MongoDB and so on.

![](https://user-images.githubusercontent.com/3907357/106446541-b8fe3580-64c3-11eb-991d-7ff4d6b48e10.png)

1. create MongoDB container in Mongo server.
```
docker run --name MongoDB -d -p 27017:27017
```
2. put below data in fluent.conf file on fluentd server
```
<match docker .**>
    @type mongo
    database nginx
    collection access
    host 192.168.0.102
    port 27017
    flush_interval 10s
```
3.put below commend to create fluentd container in the directory with saved fluentd.conf
```
docker run -d --name fluentd -p 24224:24224 -v $(pwd)/fluent.conf:/fluentd/etc/fluent.conf -e FLUENTD_CONF=fluent.conf alicek106/fluentd:mongo
```
it use fluent.conf to share fluentd container by using -v option and use it config file.

4.create container to collect the log on docker server
```
docker run -p 80:80 -d --log-driver=fluentd --log-opt fluentd-address=192.168.0.101:24224 --log-opt tag=docker.nginx.webserver ngnix
```

### amazon cloud watch log
if you use docker in EC2 on AWS you can use cloud watch log just by setting driver option without any other installation.
below is the stop to use cloud watch 
1. create IAM auth for cloud watch.
2. create log group.
3. create log stream in log group.
4. create ec2 instance can use IAM auth of cloud watch and sending log.

create docker can send the log to cloud watch
```
docker run -i -t --log-driver=awslogs --log-opt awslogs-region=ap-northeast-2 --log-opt awslogs-group=mylogs --log-opt awslogs-stream=mylogstream ubutu:14.04
``` 



