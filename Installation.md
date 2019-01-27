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

Start the PostgreSQL service and open the configuration file:
```
sudo systemctl start postgresql
sudo vim /var/lib/pgsql/9.6/data/pg_hba.conf
```

Modify `host` lines at the bottom of the file. Change the last column (the authentication method) to `md5` to allow password authentication:
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
host    all             all             0.0.0.0/0               peer
# IPv6 local connections:
host    all             all             ::1/128                 md5
```

Restart the service and enable PostgreSQL to start automatically at boot:
```
sudo systemctl restart postgresql
sudo systemctl enable postgresql
```

## Create the PostgreSQL Database and User

Change to `postgres` system user and run interactive session:
```
sudo su - postgres
psql
```

Сreate a database and a user for the project:
```
CREATE DATABASE lhdetect2;
CREATE USER myprojectuser WITH PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
\q
```

Go back to your normal user's shell session:
```
exit
```

## Create a Python Virtual Environment for the Project

Install `virtualenv` command with `pip`:
```
sudo pip install virtualenv
```

Go to your home directory and clone the project:
```
cd ~
git clone https://github.com/cscenter/lhdetect2-web.git
```

Within the project directory, create a Python virtual environment and then activate it:
```
cd ~/lhdetect2-web/lhdetect2_web
virtualenv lhd2w
source lhd2w/bin/activate
```

With your virtual environment active, install Django, Gunicorn, and the PostgreSQL adaptor locally:
```
pip install django gunicorn psycopg2
```

## Configure the Project

Migrate the initial database schema to the PostgreSQL database using the management script:
```
cd ~/lhdetect2-web/lhdetect2_web
python manage.py migrate
```

Create an administrative user for the project by typing:
```
python manage.py createsuperuser
```
You will be asked to provide a username and an email address, choose and confirm a password.

## Configure Gunicorn

Create and open a Systemd service file for Gunicorn:
```
sudo vim /etc/systemd/system/gunicorn.service
```

Insert sections below to the newly created file and specify `username` placeholders with your normal username:
```
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=username
Group=nginx
WorkingDirectory=/home/username/lhdetect2-web/lhdetect2_web/
ExecStart=/home/username/lhdetect2-web/lhdetect2_web/lhd2w/bin/gunicorn --workers 3 --bind unix:/home/username/lhdetect2-web/lhdetect2_web/lhdetect2_web.sock lhdetect2_web.wsgi:application --log-level debug

[Install]
WantedBy=multi-user.target
```

Start the Gunicorn service created above and enable it so that it starts at boot:
```
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
```

## Configure Nginx to Proxy Pass to Gunicorn

Open the main Nginx configuration file:
```
sudo vim /etc/nginx/nginx.conf
```

Open up a new server block in the configuration file:
```
http {

  . . .

  server {
      listen 80;
      server_name lhdetect.sysbio.cytogen.ru;
      server_tokens off;
      access_log  /var/log/nginx/lhdetect_access.log;
      error_log   /var/log/nginx/lhdetect_error.log;

      location = /favicon.ico { access_log off; log_not_found off; }
      location /static/ {
        root /home/username/lhdetect2-web/lhdetect2_web;
      }

      location / {
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://unix:/home/username/lhdetect2-web/lhdetect2_web/lhdetect2_web.sock;
      }
  }
}
```
Substitute your username for the `username` placeholders. Save and close the file when you are finished.

