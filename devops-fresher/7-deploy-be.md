# Deploy Backend

---

## 1. Upload source lên server

Trên Windows:

```bash
scp shoeshop-ecommerce.zip dungnc@192.168.72.99:/home/dungnc
```

```bash
sudo -i

cd /home/dungnc

unzip shoeshop-ecommerce.zip

mv shoeshop /projects/

adduser shoeshop

chown -R shoeshop. /projects/shoeshop/

chmod -R 750 /projects/shoeshop/

ls -l /projects/
```

```
apt install maven

mvn -v

vi /projects/shoeshop/src/main/resources/application.properties
```

```
apt install mariadb-server

systemctl start mariadb

netstat -tlpun

systemctl stop mariadb

ls /etc/mysql/mariadb.conf.d
vi /etc/mysql/mariadb.conf.d/50-server.cnf

systemctl start mariadb
```

![bind-address](./images/7-mariadb-address.png)

```
mysql -u root

show databases;

create database shoeshop;

create user 'shoeshop'@'%' identified by 'shoeshop';

grant all privileges on shoeshop.* to 'shoeshop'@'%';

flush privileges;

exit
```

```
mysql -h 192.168.72.99 -P 3306 -u shoeshop -p

show databases;

use shoeshop;

show tables;

source /projects/shoeshop/shoe_shopdb.sql

```

```
vi /projects/shoeshop/src/main/resources/application.properties

mvn install --help
mvn install -DskipTests=true

ls target
java -jar target/shoe-ShoppingCart-0.0.1-SNAPSHOT.jar

nohup java -jar target/shoe-ShoppingCart-0.0.1-SNAPSHOT.jar 2>&1 &
#6494

ps -ef| grep shoe

kill -9 6494

```

```
rm -rf nohup.out target/

su shoeshop

mvn install -DskipTests=true

nohup java -jar target/shoe-ShoppingCart-0.0.1-SNAPSHOT.jar 2>&1 &

```

---
