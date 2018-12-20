## Run MySQL database
```shell
docker run --name mysql-db -e MYSQL_ROOT_PASSWORD=pwd -d mysql
```

## Access MySQL

Connect to MySQL
```shell
docker exec -it mysql-db mysql -uroot -ppwd
```

MySQL commands
```shell
SHOW DATABASES;
CREATE DATABASE database_name;
USE database_name;
SELECT * FROM database_name LIMIT 10;
```shell