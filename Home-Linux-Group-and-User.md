* `groupadd group_name`
* `groupmod -n new_group_name old_group_name`
* `groupdel group_name`

***

* `useradd -c "Name Surname " -g admin -d /home/username-s /bin/bash username`
* `useradd username`
* `usermod -c "User FTP" -g system -d /ftp/username -s /bin/nologin username`
* `userdel -r username`

***

* `passwd username`
* `chage -E 2005-12-31 username`  set un effect date