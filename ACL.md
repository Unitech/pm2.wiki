- List all users: cut -d: -f1 /etc/passwd (https://github.com/coderaiser/nicki)
- Get user UID: id -u <username>
- Add group: newgrp jupiter
- Add user to group: usermod -a -G ftp tony
- Login as different user: su - <user>
- Add user as sudoer: adduser <user> sudo

## Q

- Nginx user has access to port < 1024 = **User pm2 with this same access?**

## Get binaries

```
wget https://nodejs.org/dist/v6.10.2/node-v6.10.2-linux-x64.tar.xz
tar xvfJ node-v6.10.2-linux-x64.tar.xz
node-v6.10.2-linux-x64/bin/[npm, node]
```

## Install Node.js fast

