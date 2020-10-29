Example Dockerfile

```dockerfile
# This is a comment line
FROM ubi7/ubi:7.7
LABEL description="This is a custom httpd container image"
MAINTAINER John Doe <jdoe@xyz.com>
RUN yum install -y httpd
EXPOSE 80
ENV LogLevel "info"
ADD http://someserver.com/filename.pdf /var/www/html
COPY ./src/ /var/www/html/
USER apache
WORKDIR ${HOME}
ENTRYPOINT ["/usr/sbin/httpd"]
CMD ["-D", "FOREGROUND"]
```

- `EXPOSE` is just metadata and does not actually expose the port to the host
- You may overwrite `CMD` in the `podman run` command. Just add the parameters at the end.
- `ADD` and `COPY` copy files to container with `root` ownership. Use `RUN` to change permissions afterwards.
  - `ADD` is able to download files from URLs and automatically decompresses `.tar` files automatically
- Each instruction (`RUN`, `COPY`, `ADD`) creates a new image layer. Try to keep the number of layers as low as possible: Use `&&` to combine commands. Ex:

```dockerfile
RUN yum --disablerepo=* --enablerepo="rhel-7-server-rpms" && \
    yum update -y && \
    yum install -y --setopt=tsflags=nodocs httpd
```

Build container with:
```shell
podman build -t NAME:TAG DIR
```