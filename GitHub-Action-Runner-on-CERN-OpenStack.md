1. Go to https://openstack.cern.ch/project and create a new instance with the `CC7 - x86_64` image.

2. Once setup, login as root and run

```
# basic software stack
yum -y update
yum -y install yum-plugin-priorities yum-utils
yum install -y epel-release
yum -y groupinstall development
yum -y install libffi-devel openssl-devel bzip2-devel json-c-devel curl-devel gcc-c++ which wget nano htop screen git cmake cmake3 boost-devel boost-python python-pip nginx httpd-tools device-mapper-persistent-data lvm2 bash-completion bash-completion-extras

# docker setup
yum remove -y docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum install -y docker-ce docker-ce-cli containerd.io 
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

4. Go to https://github.com/uhh-cms/analysis_playground/settings/actions/runners/new?arch=x64&os=linux and follow the instructions.