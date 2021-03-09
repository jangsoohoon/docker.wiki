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
if we delete the container like above by using -f then the image isn't deleted. it just delete the name of container.
we can check those of container by using the dangling = true
```
docker image -f dangling=true
``` 
