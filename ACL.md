- List all users: cut -d: -f1 /etc/passwd (https://github.com/coderaiser/nicki)
- Get user UID: id -u <username>
- Add group: newgrp jupiter
- Add user to group: usermod -a -G ftp tony
- Login as different user: su - <user>

## Q

- Nginx user has access to port < 1024 = **User pm2 with this same access?**