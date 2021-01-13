if you put ipconfig on the console, you can see the eth0 and lo.
docker give the IP orderly and it can be changed when restart. it makes network interface named veth when it starts the container.
veth is virtual eth.

![](https://user-images.githubusercontent.com/3907357/104183160-defc6100-5454-11eb-9157-5a6d0db4bac5.png)

* function of docker network
```
//check command deal with network
docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
c829d3b753bc        bridge              bridge              local
5e9b258fd3f4        host                host                local
08c47778df79        none                null                local
// bridge network is use automatically connected docker0 bridge.
// this network give 172.17.0.x Sequentially
```

***
docker0 is in charge of connecting veth and host eth0
***

1. bridge network
Similar with docker0, bridge network is network structure to connect each container by using new customer bridge not docker0.

```
docker network create --driver bridge mybridge
docker run -it --name mynetwork_container --net mybridge ubuntu:14.04
docker network disconnect mybridge mynetwork_container
docker network connect mybridge mynetwork_container
```

2. host network
if we set the network as host, we don't need to make network like bridge. you can use network of host.
```
docker run -it --name network_host --net host ubuntu:14.04
```

3. none network
none is mean container don't use the network.
```
docker run -it --name network_host --net none ubuntu:14.04
```

4. container network
this can share the network on other container.
```
docker run -itd --name network_host --net container:network_container_1 ubuntu:14.04
```

***
-i -t -d 옵션을사용하면 컨테이너 내부에서 셀을 실행하지만 내부로 들어가지 않으며 컨테이너도 종료 되지 않습니다. 
***

5. bridge network and --net-alias
if we use run commend with bridge network and --net-alias . we can access several container with alias name.

```
docker -itd --name network_alias_container1 --net mybridge --net-alias alicek106 ubutu:14.04
docker -itd --name network_alias_container2 --net mybridge --net-alias alicek106 ubutu:14.04
docker -itd --name network_alias_container3 --net mybridge --net-alias alicek106 ubutu:14.04

docker -it --name network_alias_ping --net mybridge ubutu:14.01

ping -c 1 alicet106
=> we can check this send the ping to the three container
``` 

6.MacVLAN network 

this gives the container physics environment by virtualizing the network interface card. so if we use MacVLan the container have the virtual physics address and can communicate with other devices in the same network.

![](https://user-images.githubusercontent.com/3907357/104412421-9311ff00-55af-11eb-8156-0246c41857fa.png)



