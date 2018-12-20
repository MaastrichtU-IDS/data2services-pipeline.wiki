## Run MariaDB
```shell
docker run --rm --name mariadb -v /data:/data -e MYSQL_ROOT_PASSWORD=pwd -d mariadb
```

## Load scripts
```shell
docker exec -i mariadb mysql -uroot -ppwd database_name < /data/load_data.sql
```

## Access MySQL

Connect to MySQL
```shell
docker exec -it mariadb mysql -uroot -ppwd
```

MySQL commands
```shell
SHOW DATABASES;
CREATE DATABASE database_name;
USE database_name;
SELECT * FROM database_name LIMIT 10;
```