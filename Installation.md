# Install lhdetect2-web

## Install the Packages

First of all, we'll download and install all of the items we need from the CentOS repositories.

Enable the EPEL and IUM repositories so that we can get the components we need:
```
sudo yum install https://centos7.iuscommunity.org/ius-release.rpm
sudo yum install epel-release
```

Install Python 3.6 along with *pip* to manage Python packages and some development packages. Also install Nginx to use as a reverse proxy for our installation: 
```
sudo yum install python36u python36u-pip python36u-devel nginx 
```

Install the PostgreSQL database system and some libraries we will need to interact with it:
```
wget https://yum.postgresql.org/9.6/redhat/rhel-7.4-x86_64/pgdg-centos96-9.6-3.noarch.rpm
rpm -i pgdg-centos96-9.6-3.noarch.rpm
yum install postgresql96-server postgresql96-contrib
```

## Set Up PostgreSQL for Django

Initialize the PostgreSQL database:
```
sudo /usr/pgsql-9.6/bin/postgresql96-setup initdb
```