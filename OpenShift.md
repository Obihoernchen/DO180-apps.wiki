### List of all resources
- `oc api-resources`
- `kubectl api-resources`

### Login

`oc login <url>`

### Environment variable config

You may save some variables to a file to source it later on. Ex: `/usr/local/etc/ocp4.config`

```bash
RHT_OCP4_MASTER_API=https://api.my.domain.com:6443
RHT_OCP4_WILDCARD_DOMAIN=apps.my.domain.com
RHT_OCP4_NEXUS_SERVER=nexus-common.my.domain.com
RHT_OCP4_DEV_USER=********
RHT_OCP4_DEV_PASSWORD=********
RHT_OCP4_GITHUB_USER=********
RHT_OCP4_QUAY_USER=********
```

### Create Application
```bash
# from Docker Hub mysql image
oc new-app mysql MYSQL_USER=user MYSQL_PASSWORD=pass MYSQL_DATABASE=testdb -l db=mysql --as-deployment-config
# from private repository
oc new-app --docker-image=myregistry.com/mycompany/myapp --name=myapp --as-deployment-config
# from source via S2I process [<image_stream>:<tag>~<app_source_code>#<branch>]
oc new-app ruby:2.0~https://github.com/openshift/ruby-hello-world#dev --name=ruby-hello --as-deployment-config
```
_Note: `--as-deployment-config` is not needed. It is just use in this course for backwards compatibility with older OpenShift versions._

#### Get default image streams
```
oc get is -n openshift
```

### Manage resources

_Note: You may use `-l app=myapp1` to filter based on a specific label._

High level overview
```
oc status
oc get
oc get <resource_type(s)>
oc get all
```
_Note: Use `-o=wide` for more details_

Detailed overview
```
oc describe <resource_type> <resource_name>
```

Export
```
oc get <resource_type> <resource_name> -o yaml
```

Import
```
oc create -f file.yaml
```

Edit
```
oc edit
```

Delete
```
oc delete <resource_type> <resource_name>
```

Exec commands inside container
```
oc exec <container_id> <options> <command>
```

### External access

Expose service
```
oc expose service mysql-openshift
```

Forward port
```
oc port-forward mysql-openshift-1-glqrp 3306:3306
```

### Force new build process
```
oc start-build php-helloworld
```

### Monitor deploy progress

```
oc get pods -w
oc logs -f bc/php-helloworld
oc logs -f dc/php-helloworld
oc logs php-helloworld-2-build -f
```

### Templates

List templates
```
oc get templates -n openshift
```

Publish template from yaml
```
oc create -f todo-template.yaml -n openshift
```

Show parameters etc. of a template
```
oc describe template mysql-persistent -n openshift
# alternative
oc process --parameters mysql-persistent -n openshift
```

Replace variables in template with actual values and create resources in OpenShift
```
oc process -f template.json -p VAR1=${VAR1} | oc create -f -
```