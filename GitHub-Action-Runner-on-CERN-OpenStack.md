1. Go to https://openstack.cern.ch/project and create a new instance with the `CC7 - x86_64` image.

2. Once setup, login as root and run

```
# basic software stack
yum -y update
yum -y install yum-plugin-priorities yum-utils epel-release
yum -y groupinstall development
yum -y install gcc-c++ openssl-devel libffi-devel zlib-devel bzip2-devel json-c-devel libcurl-devel curl-devel boost-devel boost-python python-pip which wget nano htop screen cmake cmake3 nginx httpd-tools device-mapper-persistent-data lvm2 bash-completion bash-completion-extras expat expat-devel asciidoc xmlto

# custom git setup since the runner requires >2.18 and it's not trivial to install >1.8.3 on CentOS 7
wget https://github.com/git/git/archive/refs/tags/v2.35.1.tar.gz
tar -xzf v2.35.1.tar.gz
cd git-2.35.1
make prefix=/usr install install-info
cd ..
rm -rf git-2.35.1 v2.35.1.tar.gz

# docker setup
yum -y remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum -y install docker-ce docker-ce-cli containerd.io 
systemctl start docker
curl \
    -L https://raw.githubusercontent.com/docker/compose/1.29.2/contrib/completion/bash/docker-compose \
    -o /etc/bash_completion.d/docker-compose

# firewall and port setup
setsebool -P httpd_can_network_connect 1
firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --reload
```

3. Create a less-privileged user `ghrunner` and switch to it in a screen session:

```shell
# create the user and add docker permissions
useradd ghrunner
usermod -a -G docker ghrunner

# create a screen session
screen -S ghrunner

# continue in the session
su ghrunner
cd
```

4. Go to https://github.com/uhh-cms/analysis_playground/settings/actions/runners/new?arch=x64&os=linux and follow the instructions to register the new runner.