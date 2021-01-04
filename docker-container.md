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

