### 명령어
* FROM : base image for creating.
* MAINTAINER: the info for developer.
* LABEL : META DATA (KEY VALUE PAIR)
* RUN : proceed the order in the container to make image.
* ADD : the file to be added and this will be ["file name", .... "the location to add in container"] the file can be multipul and the last item is the location to add
* WORKDIR : the directory to proceed with the order.
* EXPOSE : The expose port from the image. this just shows the container from setting expose will be using the port. just because this container made by the image set with expose. it doesn't follow that this port will be definitely connected with the host post 
* CMD : this set the commend when the container start. and this can use only one in the dockerfile.

```
FROM ubuntu: 14.04
MAINTAINER alicek106
LABEL "purpose" = "practice"
RUN apt-get update
RUN apt-get install apache2 -y
ADD test.html /var/www/html
WORKDIR /var/www/html
RUN ["/bin/bash", "-C". "echo hello >> test2.html"]
EXPOSE 80
CMD apachectl -DFOREGROUND
```

### docker build
comment is below
```
docker build -t mybuild:0.0 ./
-t : the name of image which will create.
./ : the location for dockerfile
```

### execute the docker
```
docker run -d -P --name myserver mybuild:0.0
// -P : connect between host and all of the port that is connected with EXPOSE
// this option will connect the port for expose to the port for host one by one. so we need to check which port are connected.  
```

### check port number
```
docker port myserver
```

### dockerignore
```
test.html
*.html
*/*.html
test.html? ==> htmla , htmlb
```






 
