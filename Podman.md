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