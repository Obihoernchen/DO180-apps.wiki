### Search
```
sudo podman search rhel
```
Add `-f os-official=true` to search for official images only.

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
sudo podman run -d rhscl/httpd-24-rhel7:2.4-36.8
sudo podman inspect -l -f "{{.NetworkSettings.IPAddress}}"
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
sudo podman run -e GREET=Hello -e NAME=RedHat ...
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
_Do not specify a host port to use a random port_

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

### Registry
Defined in `/etc/containers/registries.conf`  
Default port 5000

```conf
[registries.search]
registries = ["registry.access.redhat.com", "quay.io"]

[registries.insecure]
registries = ['localhost:5000']
```
Login to registries via `sudo podman login <registry>`

### Managing images

```
# Save image
sudo podman save -o mysql.tar registry.access.redhat.com/rhscl/mysql-57-rhel7:5.7
# Load image
sudo podman load -i mysql.tar
# Delete image
sudo podman rmi <image>
```

#### Tagging etc.
```
# Modifying images (not recommended)
sudo podman commit -a "Max Mustermann" <container> do180/mynginx:v1.0-SNAPSHOT
# Add more tags
sudo podman tag <container> do180/do180-custom-httpd:v1.0
# Delete tag
sudo podman rmi do180/mynginx:v1.0-SNAPSHOT
```

### Push images

First of all build you image locally and create a tag with your quay.io repo
```
sudo podman build -t $REPO .
suod podman tag $REPO quay.io/$USER/$REPO
```

Then login and push the image to the actual quay.io repo.
```
sudo podman login quay.io -u $USER
sudo podman push quay.io/$USER/$REPO
```

**Note: To pull images you might need to make your quay repository public.**

### Podman + SystemD
```bash
# create dedicated user
useradd webcontainer
passwd webcontainer
su webcontainer
mkdir -p ~/.config/containers/ ~/www

# create container
podman run -d --name web -v /home/user/webcontainer/www:/var/www:Z registry.redhat.io/rhel8/httpd-24:1-105
# create service, start service
podman generate systemd --name web --new
systemctl --user start container-web

# start user created systemd units on machine start
loginctl enable-linger
systemctl --user enable container-web
```
_Note: You may also create a system service in `/etc/systemd/system/` without `loginctl enable-linger`._

### Build

```bash
sudo podman build -t do180/mysql-57-rhel7 .
```

_Note: You may want to use `--layers=false` to not cache intermediate images during the build process (Default is true)._