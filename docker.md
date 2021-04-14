* make container
```
docker run -i -t ubuntu:14.04  
docker create -i -t --name mycentos centos:7 
```
***
differences between run and create 

run : docker pull (image is none) ==> docker create ==> docker start ==> docker attach(enter into container)

create : docker pull (image is none) ==> docker create

***

* start and enter into container
```
docker start
docker attach
```

* check image
```
docker images
```

* check container list
```
docker ps
```

* check container list which is not stoped

```
docker ps -a
```

* exit and Ctrl + P,Q
> exit is to be out from container with stoping the container
> Ctrl + P,Q is to be out from container without stopping the container.


* docker container rename
```
docker rename oldName NewName
```

* docker stop and remove
```
docker stop container_name
docker rm containner_name
```

* make connection between external IP and IP in container web application
```
docker run -i -t --name mywebserver -p 80:80 ubuntu:14.04
// -p is bind container port to host port
// docker run -i -t -p 3306:3306 -p 192.168.0.100:7777:80 ubuntu:14.04

apt-get update
apt-get install apache2 -y
service apache2 start
```

### enter docker container
```
 docker exec -it test-comment-assistant bash
```



