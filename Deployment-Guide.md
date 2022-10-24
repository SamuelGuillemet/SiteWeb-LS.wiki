# Basic deployement

Here are explanations to simply deploy this app on your server for production.

### Prerequisites

In order to complete this guide, you should have Debian 11 Bullseye running on your server with a basic firewall and at least a non-root user with `sudo` privileges configured. Don't forget to update the local `apt` index before starting this guide.
To set up a basic firewall, you can do the following:
```
# apt install firewalld
# firewall-cmd --zone=block --add-service=ssh
# firewall-cmd --zone=block --add-service=http
# firewall-cmd --zone=block --add-service=https
# firewall-cmd --zone=block --change-interface=eth0 # Replace eth0 by your own network interface
# firewall-cmd --set-default-zone=block
# firewall-cmd --runtime-to-permanent
```

### Creating PostgreSQL database

PostgreSQL is the database managment system (DBMS) that is used here for production because it fits perfectly with django's object-relation mapper.

Let's start by installing the necessary packages. Type:
```
$ sudo apt install postgresql postgresql-contrib libpq-dev
```

Now we can create the database and the user. First log into an interactive Postgres session by typing:
```
$ sudo -u postgres psql
```

We have a PostgreSQL prompt where we can set up our requirements.
Create a database for our project:
```sql
postgres=# CREATE DATABASE intervenir;
```

Create an user (use a secure password!):
```sql
postgres=# CREATE USER myuser WITH PASSWORD 'averysecurepassword';
```

Set default parameters expected by Django. This will save time by preventing django to set those paramaters at each connection to the database.
```sql
postgres=# ALTER ROLE myuser SET client_encoding TO 'utf8';
postgres=# ALTER ROLE myuser SET default_transaction_isolation TO 'read committed';
postgres=# ALTER ROLE myuser SET timezone TO 'Europe/Paris';
```

Then give our user addess to administer our new database:
```sql
postgres=# GRANT ALL PRIVILEGES ON DATABASE intervenir TO myuser;
```

To exit PostgreSQL prompt, type:
```sql
postgres=# \q
```

PostgreSQL is now set up so that Django can connect to and manage it.

### Create Python virtual environment

We install Python in order to use Django because it is a python framework. Then we install every requirement in a virtual environment because it is better to separate the environments according to what is executed there (this avoids dependency problems in particular).

First, be sure that Python3 is installed on your system:
```
$ sudo apt install python3 python3-pip python3-dev
```

Then upgrade pip and install required package (we need to access `virtualenv` command):
```
$ sudo -H pip3 install --upgrade pip3
$ sudo -H pip3 install virtualenv
```

We can start forming our project. Move into a directory where we can keep our project files and create a virtal environment:
```
$ virtualenv venv
```

In order to use this django project and install requirements, clone this repository:
```
$ git clone https://github.com/xanode/intervenir.git
```

Now activate the virtual environment, move in the directory and install python requirements:
```
$ source env-intervenir/bin/activate
(venv) $ cd intervenir
(venv) $ pip install psycopg2-binary
(venv) $ pip install -r requirements.txt
```
Notice that your prompt should have changed after the first command.

### Setting Django paramaters for production

In this repository, Django settings are set for development purposes. We need to change them for production.
Open [settings.py](intervenir/settings.py) file:
```
(venv) $ nano intervenir/settings.py
```

Be sure to import os module by adding:
```python
import os
```

If you want to you could also install `python-dotenv` to use a `.env` file where you could store your SECRET_KEY and your DB_PASSWORD : 

```python
from dotenv import load_dotenv
load_dotenv(your_dotenv_path)
SECRET_KEY = os.environ.get("SECRET_KEY")
```

Of course, we turn off debug:
```python
DEBUG = False
```
---
For CSRF (Cross-Site Request Forgery) protection in forms, we need to use a secure secret key and to keep it secret.
Let's generate a secure secret key and store it in `/etc/secret_key.txt`. Then modify the settings:
```python
with open('/etc/secret_key.txt', 'r') as f:
  SECRET_KEY = f.read().strip()
```

Now we force HTTPS for CSRF protection and add trusted origins (be sure to replace `domainname.net` by your own domain name):
```python
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True
CSRF_TRUSTED_ORIGINS = ['https://domainname.net']
```

Then we add hosts allowed to use this project:
```python
ALLOWED_HOSTS = ['xxx.xxx.xxx.xxx', 'domainname.net', 'localhost']
```
---
Change database settings in order to use PostgreSQL:
```python
with open('/etc/dbpass.txt', 'r') as f:
  dbpass = f.read().strip()

DATABASES = {
  'default': {
    'ENGINE': 'django.db.backends.postgresql_psycopg2',
    'NAME': 'intervenir',
    'USER': 'myuser',
    'PASSWORD': dbpass,
    'HOST': 'localhost',
    'PORT': '',
  }
}
```
---
In order to collect static files, simply add:
```python
STATIC_ROOT = os.getenv('STATIC_ROOT')
```

You may want to use media files in your app:
```python
MEDIA_ROOT = '/var/www/media' # for exemple
MEDIA_URL = 'media/'
```
Don't forget to add `+ static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)` after urlpatterns of [urls.py](intervenir/urls.py)

### Completing initial setup
#### Migrate database schema
**DON'T DO THIS IF YOU NEED TO MIGRATE DATA FROM SQLITE TO POSTGRESQL!!!**

Let's run `manage.py` tasks to migrate database schema to our PostgreSQL database.
```
(venv) $ ./manage.py makemigrations
(venv) $ ./manage.py migrate
```

Create a super user for the project if you need it:
```
(venv) $ ./manage.py createsuperuser
```

We can collect th static content to a specific external location (for example `/var/www/static`):
```
(venv) $ export STATIC_ROOT=/var/www/static/
(venv) $ ./manage.py collectstatic
```
After all of this you can verify taht ther is no problems:
```
(venv) $ ./manage.py check --deploy
```
---
#### Migrate data from SQLite
Before dump data from SQLite database, we have to change django's settings in order to use SQLite:
```python
DATABASES = {
  'default': {
    'ENGINE': 'django.db.backends.sqlite3',
    'NAM': BASE_DIR / 'db.sqlite3',
  }
}
```

Then, activate virtual environment and dump data:
```
$ source env-intervenir/bin/activate
(venv) $ ./manage.py dumpdata > datadump.json
```

Now change settings again to PostgreSQL backend. Make sure connection is available:
```
(venv) $ ./manage.py --run-syncdb
```

In order to exclude content type data, we start a new Django shell:
```
(venv) $ ./manage.py shell
```

Then run this:
```
>>> from django.contrib.contenttypes.models import ContentType
>>> ContentTypes.objects.all().delete()
>>> quit()
```

Finally, load data:
```
(venv) $ ./manage.py loaddata datadump.json
```

Don't forget to remove useless files:
```
$ rm datadump.json
```

### Use gunicorn to serve the project

Gunicorn is a web server gateway interface (WSGI) that allow us to bind a web server with a python application.
Let's start by installing gunicorn:
```
$ pip install gunicorn
```

Now we can leave our virtual environment:
```
(venv) $ deactivate
```

### Monitor gunicorn with supervisor
Actually there are two ways for monitoring `gunicorn`. Either we use `supervisor` or we create `systemd` socket and service files. Let's explore the both.

Install supervisor:
```
$ sudo apt install supervisor
```

Then we create a new rule. First create and open a new configuration file:
```
$ sudo nano /etc/supervisor/conf.d/SiteWebLS-gunicorn.conf
```

Write this configuration:
```desktop
[program:SiteWebLS-gunicorn]
command=/path_of_your_project/venv/bin/gunicorn SiteWebLS.wsgi:application
user=your_non_sudo_user
directory=/path_of_your_project/SiteWebLS
autostart=true
autorestart=true
```

Update `supervisor` to take care of this new configuration:
```
$ sudo supervisorctl reread
$ sudo supervisorctl update
```
---
### Monitor gunicorn with systemd
If you don't want to use `supervisor` for any reason, we can still use `systemd` to monitor gunicorn.

The `gunicorn` socket will be created at boot and will listen for connections. When a connection occurs, systemd will automatically start the `gunicorn` process to handle the connection.

Start by creating and opening a systemd socket file for `gunicorn`:
```
$ sudo nano /etc/systemd/system/gunicorn.socket
```

We describe the socket, define its location and make sure it is created at the right time by adding:
```desktop
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```
---
Then, create and open a `systemd` service:
```
$ sudo nano /etc/systemd/system/gunicorn.service
```

Start with the `[Unit]` section to specify metadata and dependencies:
```desktop
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target
```

Next we create the `[Service]` section to specify the user and group that we want to process to run under as well as the binding of gunicorn and the log settings:

```desktop
[Service]
User=your_non_sudo_user
Group=www-data
WorkingDirectory=/path_of_your_project/
ExecStart=/path_of_your_project/venv/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          SiteWebLS.wsgi:application
```

Finally, we’ll add an `[Install]` section to tell systemd what to link this service to if we enable it to start at boot:
```desktop
[Install]
WantedBy=multi-user.target
```
Our `systemd` service file is complete now. Save and close.
---
Let's enable the `gunicorn` socket:
```
$ sudo systemctl start gunicorn.socket
$ sudo systemctl enable gunicorn.socket
```

Check the status of the process to know if it was able to start:
```
$ sudo systemctl status gunicorn.socket
```

And check also if the socket file was created:
```
$ file /run/gunicorn.sock
```

If the `systemctl` status command indicated that an error occurred or if you do not find the `gunicorn.sock` file in the directory, it’s an indication that the `unicorn socket` was not able to be created correctly. Check the `gunicorn` socket’s logs by typing:
```
$ sudo journalctl -u gunicorn.socket
```

Currently, w’ve only started the `gunicorn.socket` unit so the `gunicorn.service` will not be active yet since the socket has not yet received any connections. We can check this by typing:
```
$ sudo systemctl status gunicorn
```
`Active: inactive (dead)` should be written.

To test the socket activation mechanism, we can send a connection to the socket through `curl` by typing:
```
$ curl --unix-socket /run/gunicorn.sock localhost
```

The HTML ouput of the web application should be prompted. We can verify that the `gunicorn` service is running by typing:
```
$ sudo systemctl status gunicorn
```
`Active: active (running)` should be written.

If the output from curl or the output of systemctl status indicates that a problem occurred, check the logs for additional details:
```
$ sudo journalctl -u gunicorn
```

Check `/etc/systemd/system/gunicorn.service` file for problems. If any changes has to be made to this file, reload the daemon to reread the service definition and restart the process by typing:
```
$ sudo systemctl daemon-reload
$ sudo systemctl restart gunicorn
```
Make sure you troubleshoot the above issues before continuing.

### Use Nginx as a reverse proxy

The first thing you need to do is to install `nginx`:
```
$ sudo apt install nginx
```

Then create the configuration file for `Nginx`:
```
$ sudo nano /etc/nginx/sites-available/lucie-lebreton.fr.conf
```

Inside the file type: 
```nginx
server {
        listen                               443 ssl http2;
        listen                               [::]:443 ssl http2;
        server_name                          lucie-lebreton.fr;


        # security headers
        add_header X-XSS-Protection          "1; mode=block" always;
        # add_header X-Content-Type-Options  "nosniff" always;
        add_header Referrer-Policy           "strict-origin-when-cross-origin" always;
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

        # . files
        location ~ /\.(?!well-known) {
            deny all;
        }

        location / {

            include proxy_params;
            proxy_pass http://unix:/run/gunicorn.sock;

            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
            proxy_pass_header Content-Type;
        }

        # Django media
        location /media/ {
            root /var/www;
        }

        # Django static
        location /static/ {
            root /var/www;
        }

        # favicon.ico
        location = /favicon.ico {
            log_not_found off;
            access_log    off;
        }
        # gzip
        gzip            on;
        gzip_vary       on;
        gzip_proxied    any;
        gzip_comp_level 6;
        gzip_types      text/plain text/css text/xml application/json application/javascript application/rss+xml application/atom+xml image/svg+xml;

}
#HTTP redirect
server {
        listen      80;
        listen      [::]:80;
        server_name lucie-lebreton.fr;

        location / {
            return 301 https://lucie-lebreton.fr$request_uri;
        }
}

# subdomains redirect
server {
    listen              443 ssl http2;
    listen              [::]:443 ssl http2;
    server_name         *.lucie-lebreton.fr;

    # SSL
    return              301 https://lucie-lebreton.fr$request_uri;
}
```

Now we add to a default conf to the file to avoid the sending of request without `Host` to django application:
```nginx
server {
        listen 80;
        listen 443;
        return 444;
}
```
Save and close this file.

Then we activate the file:
```
$ sudo ln -s /etc/nginx/sites-available/intervenir /etc/nginx/sites-enabled
```

Then we test the conf file :
```
$ sudo nginx -t
```

If there is no error:
```
$ sudo systemctl restart nginx
```

Now the configuration should be good and you are able to view the django app inside your web browser !

---
If you modify the `Nginx` conf file do:
```
sudo nginx -t && sudo systemctl restart nginx
```