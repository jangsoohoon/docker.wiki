* create docker container for postgres
```
docker run --name bp-postgres -e POSTGRES_PASSWORD=changeMe123! -d postgres 
```

* cp local file to container
```
cp E:\shjang\AI_hub\scalarsapi.tar bp-postgres:/root
```

* enter container bash
```
docker exec -it bp-postgres bash 
```
* enter psql
```
psql -U postgres
```

* create database or exec query

* 
* restore postgresql
```
docker exec bp-postgres pg_restore -c -h localhost -U postgres -d bp_prod_for_dev -v "/root/scalarsapi.tar" -W
```