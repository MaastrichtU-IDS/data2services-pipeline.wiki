## Run MariaDB
```shell
docker run --rm --name mariadb -v /data:/data -e MYSQL_ROOT_PASSWORD=pwd -d mariadb
```

## Connect to MySQL

```shell
docker exec -it mariadb mysql -uroot -ppwd
```

### MySQL commands
```shell
SHOW DATABASES;
CREATE DATABASE database_name;
USE database_name;

SHOW TABLES;
SELECT * FROM table_name LIMIT 10;
```

### Load scripts
```shell
docker exec -i mariadb mysql -uroot -ppwd database_name < /data/load_data.sql
```

## JDBC URL
`jdbc:mariadb://localhost:3306/DB?user=root&password=myPassword`