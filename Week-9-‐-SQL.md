# Class Activity 9.1 SQLi Review

## Setup

### 1. Enable and Start MySQL
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/01118e61-79ef-472e-bd59-1f3e56130ac1" />

**MySQL was already installed changed to MariaDB so the command `mysql_secure_installation` has changed a bit**
```bash
# Run through the MariaDB installation

sudo mariadb-secure-installation


Hit Enter for root pass

Unix Auth: N
Change Root Pass: Y
Enter in new root password: ____
Remove anon users: Y
Disallow root login remotely: Y
Remove test database: Y
Reload privileges: Y
```

### 2. Git clone the repo into a new directory

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/3c35d28e-0104-43d0-8a5d-c6523aba553b" />

### 3. Start a php web shell `sudo php -S 127.0.0.1:8090 -t .`
**Make sure you run with sudo otherwise it will not work!**

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/eebc3e65-575e-450d-85fa-c127127f2c1c" />


### 4. Navigate to the right address and host
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/8e3eff8f-c243-45e6-a37e-d2e591205137" />

### 5. When on the web page navigate to the first link **Setup Database for labs**
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/01933366-e421-434d-a70e-994b14465381" />

### 6. Edit the config file
/SEC335/Week9/sqli-labs/Less-1/index.php

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/30df177a-7a41-4345-83fb-9d015281f973" />


### Deliverables 
1.  Display the Login name and password for arbitrary user
<img width="956" height="463" alt="image" src="https://github.com/user-attachments/assets/e53c2b76-9075-46e7-add4-31a7651e94c7" />

2.  Error condition when number of columns are exceeded
<img width="958" height="463" alt="image" src="https://github.com/user-attachments/assets/29f111eb-8830-4f1c-8cd2-7662a798c80b" />
<img width="958" height="463" alt="image" src="https://github.com/user-attachments/assets/29f111eb-8830-4f1c-8cd2-7662a798c80b" />

3.  A Union select that displays your own value for login name and password
4.  Another union that displays the mysql user and database
5.  A union that dumps all the tables in the current database
6.  A union that dumps all the usernames and passwords