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




