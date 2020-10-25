### List of all resources
- `oc api-resources`
- `kubectl api-resources`

### Login

`oc login <url>`


Forward port:
```
oc port-forward mysql-openshift-1-glqrp 3306:3306
```

Create App:
```bash
# from Docker Hub mysql image
oc new-app mysql MYSQL_USER=user MYSQL_PASSWORD=pass MYSQL_DATABASE=testdb -l db=mysql --as-deployment-config
# from private repository
oc new-app --docker-image=myregistry.com/mycompany/myapp --name=myapp --as-deployment-config
# from source via S2i process
oc new-app https://github.com/openshift/ruby-hello-world --name=ruby-hello --as-deployment-config
```
_Note: `--as-deployment-config` is not needed. It is just use in this course for backwards compatibility with older OpenShift versions._
