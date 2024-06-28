# MySQL Course Setup

## Docker MySQL Setup

Create Docker container with MySQL database:

    docker run --name mysql8BD -e MYSQL_ROOT_PASSWORD=123456 -d mysql:8.0.0

Start container:

    docker start mysql8BD 

Stop container:

    docker start mysql8BD 

Connection Info:

    JDBC URL: `jdbc:mysql://localhost:3306/zup`

    Username: `root`

    Password: `123456`

Note: This stores the data inside the container - when you delete the container, the data is deleted as well.

## Access the MySQL Shell
Use the docker exec command to access the MySQL shell inside the running container. Replace mysql8BD  with the actual name of your MySQL container if it's different:

    docker exec -it mysql-db mysql -u root -p

## Enter the root password (rootpassword) when prompted:
  ```Enter password:```


## Create a new database:

~~~~sql
mysql> CREATE DATABASE newdatabase;
Query OK, 1 row affected (0.01 sec)
~~~~

~~~~sql
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mydatabase         |
| newdatabase        |
+--------------------+
3 rows in set (0.00 sec)
~~~~