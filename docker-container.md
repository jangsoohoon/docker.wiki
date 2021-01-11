* A container can have the multiple application but it is good to have an application because it is easier and useful to control the resource and 
Ensure independence

```
docker run -d --name wordpressdb -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=wordpress mysql:5.7
docker run -d -e WORDPRESS_DB_PASSWORD=password --name Wordpress --link wordpressdb:MySQL -p 80 wordpress
// -d execute the container in background
// -e set the Environment variable
```

* docker volume
when we create the container with the image the image becomes read-only. and the changes will be stored in the container.
So the structure is below.
![](https://user-images.githubusercontent.com/3907357/103513510-1cd61400-4eae-11eb-960c-32939d135bff.png)
but if the container was deleted the changes will be disappeared. (it is very easy to remove docker container)
So there is some solution to prevent to do this. 
One of the easiest solutions is to use the volume.

1. share host and volume.
```
docker run -d --name wordpressdb_hostvolum -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=wordpress \
-v /home/wordpressdb:/var/lib/mysql mysql:5.7
// connect /home/wordpressdb to /var/lib/mysql which is basic strage for mysql
docker run -d -e WORDPRESS_DB_PASSWORD=password --name Wordpress_hostvolum --link wordpressdb:MySQL -p 80 wordpress
```
* when the host directory existed the directory will be replaced which mean the original content in the directory will be disappeared.

2.share the container with the volum container with -v option
```
docker run -i -t \
--name volume_from_container \
--volumes-from volume_overide \
ubuntu:14.04
```
![](https://user-images.githubusercontent.com/3907357/104179629-8080b400-544f-11eb-98f8-b4628eec8c44.png)

3. use docker volume
```
docker volume create --name myvolume
docker volume ls

docker run -i -t --name myvolume_1 -v myvolume:/root/ ubuntu:14.04
echo hello, volume! >> /root/volume
docker run -i -t --name myvolume_2 -v myvolume:/root/ ubuntu:14.04
cat /root/volume

// check volume info
docker inspect --type volume myvolume
// remove all unused volume
docker volume prune
```
