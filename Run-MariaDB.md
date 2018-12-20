## Run MariaDB
```shell
docker run --rm --name mariadb -v /data:/data -e MYSQL_ROOT_PASSWORD=pwd -d mariadb
```

## Access MySQL and load scripts
```shell
docker exec -it mariadb mysql -uroot -ppwd
	SHOW DATABASES;
	CREATE DATABASE database_name;

docker exec -i mariadb mysql -uroot -ppwd database_name < /data/load_data.sql
```