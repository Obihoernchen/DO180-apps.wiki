### List of all resources
- `oc api-resources`
- `kubectl api-resources`

### Login

`oc login <url>`


Forward port:
```
oc port-forward mysql-openshift-1-glqrp 3306:3306
```

Create App from Docker Hub image mysql:
```bash
oc new-app mysql --as-deployment-config MYSQL_USER=user MYSQL_PASSWORD=pass MYSQL_DATABASE=testdb -l db=mysql
```
_Note: `--as-deployment-config` is not needed. It is just use in this course for backwards compatibility with older OpenShift versions._
