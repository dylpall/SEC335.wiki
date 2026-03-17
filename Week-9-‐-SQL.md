# Class Activity 9.1 SQLi Review

## Setup

1. Enable and Start MySQL
<img width="1256" height="143" alt="image" src="https://github.com/user-attachments/assets/01118e61-79ef-472e-bd59-1f3e56130ac1" />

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

2. Git clone the repo into a new directory

<img width="606" height="199" alt="image" src="https://github.com/user-attachments/assets/3c35d28e-0104-43d0-8a5d-c6523aba553b" />

3. Start a php web shell `php -S 127.0.0.1:8090 -t .`
<img width="757" height="158" alt="image" src="https://github.com/user-attachments/assets/eebc3e65-575e-450d-85fa-c127127f2c1c" />


4. Navigate to the right address and host
<img width="746" height="377" alt="image" src="https://github.com/user-attachments/assets/8e3eff8f-c243-45e6-a37e-d2e591205137" />
