
* groupadd group_name   # create group
* groupdel group_name   # delete group
* groupmod -n new_group_name old_group_name   # rename group

* useradd -c "Name Surname " -g admin -d /home/user1 -s /bin/bash user1   # create user and set attribute
* useradd username     # simple create user
* userdel -r username    # delete user
* usermod -c "User FTP" -g system -d /ftp/user1 -s /bin/nologin username  # change user attribute 
* passwd username        # chanage user password                       