* make container
```
docker run -i -t ubuntu:14.04  
docker create -i -t --name mycentos centos:7 
```
***
differences between run and create 

run : docker pull (image is none) ==> docker create ==> docker start ==> docker attanch(enter into container)

create : docker pull (image is none) ==> docker create

***

* check image
```
docker images
```

* check container list
```
docker ps
```

* exit and Ctrl + P,Q
> exit is to be out from container with stoping the container
> Ctrl + P,Q is to be out from container without stopping the container.



