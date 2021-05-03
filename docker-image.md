### docker search to search image in registory
```
docker search ubuntu
```

### make docker image 
```
 docker run -it --name commit_test ubuntu:14.04
 echo test_first >> first
 docker commit -a "alicek106" -m "my first commit" commit_test commit_test:first // [REPOSITORY[:TAG]]
 // -a author this include the metadata that indicate author
 // -m commit message
docker images
```

### docker remove
```
docker rmi commit_test:first
```
if we have another container that have image of commit_test So we should below
```
docker stop commit_test2 && docker rm commit_test2
docker rmi commit_test:first
```
if we delete the container like above by using -f then the image isn't deleted. it just deletes the name of the container.
we can check those of container by using the dangling = true
```
docker image -f dangling=true
``` 

remove all container
```
 docker stop $(docker ps -a -q)
 docker rm $(docker ps -a -q)
```

remove all images
```
docker rmi $(docker images -q) 
```

[docker image 다양한 삭제 방법](https://velog.io/@soonbee/docker-image%EB%A5%BC-%EC%82%AD%EC%A0%9C%ED%95%98%EB%8A%94-%EB%8B%A4%EC%96%91%ED%95%9C-%EB%B0%A9%EB%B2%95%EB%93%A4)

### docker save
sometimes we need to save an image as a binary. So in this case we can use docker save. this will save including commend of the container, image name, tag.
```
docker save -o ubuntu_14_04 ubuntu:14.04
// -o is the filename which will extract
``` 
### docker load
we can load the saved image and this has all of the metadata from the saved image. So this will exactly the same image.
```
docker load -i ubuntu_14_04.tar
```

### deploy the image
we can deploy the image by extracting the image as a file but this is hard to deploy when the file will be large and there are too many engin.
one of the way to solve this is to use the docker hub.
and second is to use docker private registry.

### docker hub 
```
docker run -i -t --name commit_container1 ubutu:14.04
echo my first push >> test
docker commit commit_container1 my-image-name:0.0
// we need repository name so we should add repository name by using tag.
docker tag my-image-name:0.0 alicek107/my-image-name:0.0
doker login
docker push alicek107/my-image-name:0.0

```

### private registry
we should make 


