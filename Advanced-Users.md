## HTTPS (SSL) Proxy

If you want to use HTTPS with pagermon then you need to setup a Proxy using Nginx or Apache or a 3rd party proxy

### **Nginx Proxy**

How to setup Nginx Proxy

### **Apache Proxy**

How to setup Apache Proxy

## Switching to MySQL Database

### **Pre Requisities**

### **Configuration**

### **Known Issues**

**ER_LOCK_WAIT_TIMEOUT**

When running aliasRefresh on large databases, you may encounter the following error 
````
error : update `messages` set `alias_id` = (select `id` from `capcodes` where `messages`.`address` like `capcodes`.`address` order by REPLACE(address, '_', '%') DESC LIMIT 1) - ER_LOCK_WAIT_TIMEOUT: Lock wait timeout exceeded; try restarting transaction
````
**Workaround**

To be added

~~**ER_TOO_LONG_KEY**~~ **FIXED IN 0.3.2**

~~Some installations of MySQL (MariaDB) may throw this error on initial setup~~

```` 
error : alter table `capcodes` add unique `cc_pk_idx`(`id`, `address`) - ER_TOO_LONG_KEY: Specified key was too long; max key length is 767 bytes
````

~~**Fix**~~

~~Open the mysql console~~
````
sudo mysql
USE DATABASE 'databasename';
ALTER DATABASE databasename CHARACTER SET utf8 COLLATE utf8_general_ci;
````
