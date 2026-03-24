# Class Activity 10.1 - Linux Permission Vulnerabilities

Create the script below:
```c
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 Illustrate SUID Programs
* based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure run the following
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/

int main(int argc, char *argv[])
{
    struct passwd *pw;
    uid_t uid;

    uid = geteuid();
    pw = getpwuid(uid);
    if (pw)
    {
        puts(pw->pw_name);
        exit(EXIT_SUCCESS);
    }
    else
    {
        puts("Error");
        exit(EXIT_FAILURE);
    }
}
```

After you create the script run this command: `sudo gcc effective_user.c -o effective_user`

Now whenever you run the script you should see your user:
```
./effective_user
champuser

sudo ./effective_user
root
```

If **effective_user** file is owned by root, change it so champuser owns the file.  
`sudo chown champuser:champuser effetive_user`

If you are looking for your program you can run the following:
```
find / -perm -4000 -type f 2>/dev/null
```


SSH into 10.0.17.200 with your cyber.local user and password: `ssh ____.____@cyber.local@10.0.17.200`




## Deliverables

### Deliverable 1
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/c82fa637-f3ed-4996-afaa-fe596d2cc23f" />

### Deliverable 2
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/347bb412-3058-4d0d-a61a-d02e294d5dda" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/af060797-77a4-470c-b31c-537c99699133" />

### Deliverable 3
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/07f61a88-b13f-4374-98d8-045ef6ade4cb" />

### Deliverable 4
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/00bc0b1c-4cc0-4115-9896-bdcacd68f0aa" />

### Deliverable 5
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/3927b680-b7b2-4361-be92-deb1074c2135" />

### Deliverable 6
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/bb31590a-f8a3-486a-8b94-e6d41488ebd6" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/ea69f44f-0593-43c3-9d81-037e8b3dbec7" />

### Deliverable 7
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/540f9aae-e9cb-4d24-976c-f0ba352ae0c5" />


# Lab 10.2 - Exploiting Nancurinir

