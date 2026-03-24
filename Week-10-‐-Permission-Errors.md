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


## Deliverables

### Deliverable 1
<img width="456" height="238" alt="image" src="https://github.com/user-attachments/assets/c82fa637-f3ed-4996-afaa-fe596d2cc23f" />
