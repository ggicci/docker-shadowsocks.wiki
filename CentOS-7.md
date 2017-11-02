```bash
#!/usr/bin/env bash

set -o errexit
set -o pipefail

yum install -y yum-utils
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum makecache fast

yum install -y docker-ce
systemctl start docker
systemctl enable docker.service

docker pull ggicci/shadowsocks
# replace `<pass>` next line with your own password
docker run -d -p 8388:8388 ggicci/shadowsocks -s 0.0.0.0 -p 8388 -m aes-256-cfb -k <pass>
```