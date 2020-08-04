### Search
```
sudo podman search rhel
```

### Pull
```
sudo podman pull rhel
```

### Show images
```
sudo podman images
```

### Run
```
sudo podman run ubi7/ubi:7.7 echo "Hello!"
```
Show running
```
sudo podman ps
```

### Run in background + inspect
```
[student@workstation ~]$ sudo podman run -d rhscl/httpd-24-rhel7:2.4-36.8
ff4ec6d74e9b2a7b55c49f138e56f8bc46fe2a09c23093664fea7febc3dfa1b2
[student@workstation ~]$ sudo podman inspect -l \
> -f "{{.NetworkSettings.IPAddress}}" 
10.88.0.68
```

### Latest container
```
-l
```

### Name container
```
--name <name>
```

### Interactive
```
sudo podman run -it ubi7/ubi:7.7 /bin/bash
```

To running container
```
sudo podman exec -it <name> /bin/bash
```

### Env vars
```
[student@workstation ~]$ sudo podman run -e GREET=Hello -e NAME=RedHat \
```

### Port forwarding
```
-p 8080:80
```
Limit to localhost:
```
-p 127.0.0.1:8080:80
```
Check forwarded ports
```
sudo podman port <name>
```
_Do not specify a host port to use a random port._

### Control states
Stop
```
sudo podman stop <name>
```
Kill
```
sudo podman kill <name>
```
Restart
```
sudo podman restart <name>
```
Remove
```
sudo podman rm <name> # or -a for all
```

### Logs
```
sudo podman logs <name>
```

### Persistent storage
```bash
sudo mkdir -pv /var/local/mysql
# SeLinux context needs to be container_file_t
sudo semanage fcontext -a -t container_file_t '/var/local/mysql(/.*)?'
sudo restorecon -R /var/local/mysql
# ownership needs to match container user
sudo chown -Rv 27:27 /var/local/mysql

sudo podman run --name persist-db -d -v /var/local/mysql:/var/lib/mysql/data -e MYSQL_USER=user1 -e MYSQL_PASSWORD=mypa55 -e MYSQL_DATABASE=items -e MYSQL_ROOT_PASSWORD=r00tpa55 rhscl/mysql-57-rhel7
```