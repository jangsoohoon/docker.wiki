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


