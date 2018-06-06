# How to release confd

### 1. create git tag for [yunify/confd](https://github.com/yunify/confd), for examples [v0.13.12](https://github.com/yunify/confd/releases/tag/v0.13.12)

[travis-ci](https://github.com/yunify/confd/blob/master/.travis.yml) will build confd for Linux/macOS/windows/alpine:

- confd-alpine-amd64.tar.gz
- confd-darwin-amd64.tar.gz
- confd-linux-amd64.tar.gz
- confd-windows-386.zip

then the travis will add the linux/windows confd target to the [AppcenterAgent](https://github.com/QingCloudAppcenter/AppcenterAgent).

### 2. create git tag [AppcenterAgent](https://github.com/QingCloudAppcenter/AppcenterAgent), for example [v1.0.4](https://github.com/QingCloudAppcenter/AppcenterAgent/releases/tag/v1.0.4)

TODO
