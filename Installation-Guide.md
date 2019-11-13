**NOTE: Azavea is working on support for Ubuntu 18.04 and Python 3**

If your intention is to set up OpenTreeMap for development and contribute to the open source project,
we recommend you use the [otm-vagrant project](https://github.com/OpenTreeMap/otm-vagrant) 
instead of following these steps. That will get you a development environment much more quickly.

However, if your intent is to set up a "production" OpenTreeMap server, read on.

This guide assumes use of 64-bit Ubuntu 14.04. Do not attempt with 32-bit.

# Table of Contents

1. [Install basics](#step-1-install-basics)
2. [Postgres and PostGIS](#step-2-install-the-postgresql-database-and-postgis)
3. [Django and the OTM Django apps](#step-3-install-django-and-the-otm-django-apps)
4. [OTM ecoservice](#step-4-install-the-otm-ecoservice)
5. [OTM tiler](#step-5-install-the-otm-tiler)
6. [nginx HTTP server](#step-6-install-and-configure-the-nginx-http-server)
7. [Upstart scripts](#step-7-add-upstart-scripts-in-init)
8. [Start services](#step-8-all-systems-go)
9. [Create OTM user account](#step-9-create-an-opentreemap-account)
10. [Create treemap instance](#step-10-create-a-treemap-instance)
11. [Visit your map](#step-11-visit-your-map)
12. [Add a test tree](#step-12-add-a-test-tree)
12. [Troubleshooting](#troubleshooting)

# Step 1: Install basics

The vast majority of commands in this guide require superuser permissions. If you're comfortable, go ahead and `sudo su` to change to the root user to save yourself some repetitive sudo'ing.

```Shell
apt-get update
apt-get install python-setuptools python-software-properties git
```

We'll add a couple of PPA repositories that will let us get the G++ standard library and Node.js without building them from source, then run `apt-get update` again.

```Shell
add-apt-repository -y ppa:ubuntu-toolchain-r/test
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
apt-get update
```

Next, let's get Node.js and Redis, both required by the [otm-tiler](https://github.com/OpenTreeMap/otm-tiler).

```Shell
apt-get install nodejs redis-server
```

Then let's install `yarn`, which is used to install javascript dependencies for both OTM Tiler and OTM Django application.
```shell
npm install -g yarn
```

Finally, let's get the GIS modules required by GeoDjango and PostGIS, `pip` (for dependencies of the OTM Django app), `sendmail` (a mailserver, needed by OTM), and dependencies of `pillow` (a python image handling library).

```Shell
apt-get install gettext libproj-dev libgdal1-dev build-essential python-pip python-dev
apt-get install sendmail
apt-get install libfreetype6-dev
```

**Optional: For running tests**
If you're setting up a development environment for OTM, you'll want `xvfb` and `firefox` to be able to run the UI test suite:

```Shell
apt-get install xvfb firefox
```

# Step 2: Install the PostgreSQL database and PostGIS

OTM requires PostgreSQL 9.3+ and PostGIS 2.1+.

```Shell
apt-get install postgresql postgresql-server-dev-9.3 postgresql-contrib postgresql-9.3-postgis-2.1
```

Now we need to start Postgres and create a user, database, and extensions for OTM to use.

If you want to use config files from the [otm-vagrant](https://github.com/OpenTreeMap/otm-vagrant) project without any editing, use `otm` as your database name, `otm` as your database user, and `otm` as your database user's password. However, don't use these values in a production environment!

Note: if building a development environment, use `SUPERUSER` in place of `ENCRYPTED` in the `CREATE USER` command below so the django tests will work. (Also note that Django tests would fail if the PostGIS extension were created in the template1 database, so we create it in the OTM database.)

```Shell
service postgresql start
sudo -u postgres psql -c "CREATE USER pick_an_otm_username ENCRYPTED PASSWORD 'pick_a_password'"
sudo -u postgres psql template1 -c "CREATE EXTENSION IF NOT EXISTS hstore"
sudo -u postgres psql template1 -c "CREATE EXTENSION IF NOT EXISTS fuzzystrmatch"
sudo -u postgres psql -c "CREATE DATABASE pick_an_otm_db_name OWNER pick_an_otm_username"
sudo -u postgres psql pick_an_otm_db_name -c "CREATE EXTENSION IF NOT EXISTS postgis"
```

# Step 3: Install Django and the OTM Django apps

Now we'll clone the `otm-core` repo (containing the OTM Django apps) and install its Python requirements.

```Shell
mkdir /usr/local/otm
cd /usr/local/otm
git clone https://github.com/OpenTreeMap/otm-core.git
mv otm-core app

cd /usr/local/otm/app
pip install -r requirements.txt
```
If you're building a development server, also install the development and test requirements:
```Shell
pip install -r dev-requirements.txt
pip install -r test-requirements.txt
```

We'll need to create a `local_settings.py` file:

```Shell
touch /usr/local/otm/app/opentreemap/opentreemap/settings/local_settings.py
```

Edit `local_settings.py` to contain the following:

```python
STATIC_ROOT = '/usr/local/otm/static'
MEDIA_ROOT = '/usr/local/otm/media'

DATABASES = {
    'default': {
        'ENGINE': 'django.contrib.gis.db.backends.postgis',
        'NAME': 'otm',  # substitute your database name
        'USER': 'otm',  # substitute your database username
        'PASSWORD': 'otm',  # substitute your database password
        'HOST': 'localhost',
        'PORT': '5432'
    }
}

CELERY_BROKER_URL = 'redis://localhost:6379/'
CELERY_RESULT_BACKEND = 'redis://localhost:6379/'

EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'localhost'
EMAIL_PORT = 25
```

For a production environment please see the discussion of 
[`ALLOWED_HOSTS`](https://docs.djangoproject.com/en/1.9/ref/settings/#allowed-hosts), and include:

```python
DEBUG = False
ALLOWED_HOSTS = ['.example.com', 'localhost']  # substitute your domain name
```

But for a development environment, include instead:

```python
DEBUG = True
EXTRA_UNMANAGED_APPS = ('django_extensions',)
```

## Client side assets

First we fetch Node.js modules used by OTM's JavaScript.

```Shell
cd /usr/local/otm/app
yarn
```

Now we set up folders for our static CSS and Javascript assets (note that these folders are referenced in `local_settings.py`) and
bundle them using `npm run build`.

First make some folders:
```Shell
mkdir -p /usr/local/otm/static
mkdir -p /usr/local/otm/media
```

For a production environment, run:
```Shell
python opentreemap/manage.py collectstatic_js_reverse  # Lets us avoid hardcoding URLs in JavaScript
yarn run build
python opentreemap/manage.py collectstatic --noinput --clear
```

If you're building a development environment, you can instead run
```
yarn run build-dev
python opentreemap/manage.py collectstatic --noinput --clean
```

## Database migrations

Now, we'll run Django management commands to apply database migrations and create a system user:

```Shell
cd /usr/local/otm/app/opentreemap
python manage.py migrate
python manage.py create_system_user
```

# Step 4: Install the OTM ecoservice

OTM uses the ecoservice to calculate the ecosystem benefits of trees.
The [ecoservice repo](https://github.com/OpenTreeMap/otm-ecoservice) is written in the [Go language](http://golang.org/), so we'll need to install Go and its build tool `godep` (which requires `mercurial`) as well.

```Shell
cd /usr/local
wget "https://storage.googleapis.com/golang/go1.2.2.linux-amd64.tar.gz" -O go.tar.gz
tar -C /usr/local -xzf go.tar.gz
export PATH="$PATH:/usr/local/go/bin"

apt-get install libgeos-dev mercurial
export GOPATH="/tmp/.gopath"
mkdir $GOPATH || true
go get github.com/tools/godep
sudo ln -sf $GOPATH/bin/godep /usr/local/bin/godep
```

Now clone the `otm-ecoservice` repo and build the ecoservice.

```Shell
git clone https://github.com/OpenTreeMap/otm-ecoservice.git
mv otm-ecoservice ecoservice
cd ecoservice
export GOPATH="/usr/local/ecoservice"
make build
```

# Step 5: Install the OTM tiler

The OTM tiler creates PNG tiles for the map page, showing the locations of trees. Clone the `otm-tiler` repository and move it to a simpler folder name:

```Shell
cd /usr/local
git clone https://github.com/OpenTreeMap/otm-tiler.git
mv otm-tiler tiler
```

Now we need to install a few dependencies, and then run `yarn` to install the tiler:

```Shell
apt-get install checkinstall g++ libstdc++-5-dev pkg-config libcairo2-dev libjpeg8-dev libgif-dev libpango1.0-dev
cd /usr/local/tiler
yarn
```

# Step 6: Install and configure the nginx HTTP server

```Shell
apt-get install nginx
```

We'll need to create an `/etc/nginx/sites-available/otm.conf` file like the [default in the otm-vagrant project](https://github.com/OpenTreeMap/otm-vagrant/blob/master/configs/etc/nginx/sites-available/otm.conf). It should define a server for the OTM app and some other details like the below:

```Nginx
include includes/upstreams/*;

server {
  listen 80 default_server;
  
  client_max_body_size 20M;

  include includes/locations/*;
}
```

You can use the one from `otm-vagrant` directly too...

```Shell
cd /etc/nginx/sites-available
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/nginx/sites-available/otm.conf
```

Once we've added the file in the `sites-available` directory, we need to symlink it to the `sites-enabled` directory to enable it to be served by nginx:

```Shell
cd /etc/nginx
rm sites-enabled/default
ln -s /etc/nginx/sites-available/otm.conf /etc/nginx/sites-enabled/otm.conf
```

## Location and Upstream definitions

Now we need to create some directories.

```Shell
mkdir -p /etc/nginx/includes/upstreams
mkdir -p /etc/nginx/includes/locations
chown www-data:www-data /etc/nginx/includes
chown www-data:www-data /etc/nginx/includes/upstreams
chown www-data:www-data /etc/nginx/includes/locations
```

And add the relevant files from the `otm-vagrant` project:

```Shell
cd /etc/nginx/includes/locations
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/nginx/includes/locations/app
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/nginx/includes/locations/tiler

cd ../upstreams
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/nginx/includes/upstreams/app
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/nginx/includes/upstreams/tiler
```

# Step 7: Add upstart scripts in /init

We'll need to add [upstart](http://upstart.ubuntu.com/index.html) scripts for the [Gunicorn](http://gunicorn.org/) app server, the [celery](http://www.celeryproject.org/) daemon, the OTM tiler, and the OTM ecoservice.

If you've been following this guide you can use the `otm-vagrant` scripts below without editing them. However, if 
any configuration parameters differ from the environment variable defaults listed for the 
[ecoservice](https://github.com/OpenTreeMap/otm-ecoservice/blob/master/README.md) or 
[tiler](https://github.com/OpenTreeMap/otm-tiler/blob/master/README.md),
be sure to edit the scripts to [set environment variables](http://upstart.ubuntu.com/cookbook/#env) with appropriate values.

```Shell
cd /etc/init
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/init/otm-unicorn.conf
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/init/celery.conf
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/init/tiler.conf
wget https://raw.githubusercontent.com/OpenTreeMap/otm-vagrant/master/configs/etc/init/ecoservice.conf
```

Unless you're running using a Vagrant VM, you'll need to modify the line `start on vagrant-mounted` with `start on runlevel [2345]`.

You'll also need to replace the environment variables in `otm-unicorn.conf` with your own [Google Maps API key](https://developers.google.com/maps/documentation/javascript/get-api-key) and [Esri API credentials](https://developers.arcgis.com/documentation/core-concepts/security-and-authentication/accessing-arcgis-online-services/).

It shouldn't be necessary, but you may want `upstart` to reload these scripts if for some reason the changes don't take immediately:

```Shell
initctl reload-configuration
```

# Step 8: All systems go!

Let's start all the services.

```Shell
service redis-server restart
service otm-unicorn restart
service celery restart
service tiler restart
service ecoservice restart
service nginx restart
```

# Step 9: Create an OpenTreeMap account

With any luck, things should be humming along now. Visit your OTM server in a browser, by visiting `http://localhost` from your server (if it has a GUI environment) or `http://<server-name>`. You should see the OpenTreeMap skeleton page.

In the top right corner, there's a button to "sign up".

[[images/sign_up_button.png]]

Click it and fill out the form to create an account. Take note of your username, and enter a valid email so you can use the activation link that will be sent out (via `sendmail`):

[[images/sign_up_form.png]]

If you don't receive an activation email, try sending yourself a test email:

```shell
echo "Subject: test" | /usr/lib/sendmail -v youremail@yourdomain.com
```
If you don't receive the test email, the problem is with `sendmail` and not with OTM. Study the output and work to resolve the problem.

If you do receive the test email but get no email when signing up a new user, double-check the email settings in `local_settings.py` and make sure you've restarted the `otm-unicorn` service.

# Step 10: Create a treemap instance

Treemaps are created via the `create_instance` Django management command. For example:

```Shell
cd /usr/local/otm/app/opentreemap
python manage.py create_instance Philadelphia --url_name=philly --user=your_user_here --center=-75.1,40.0
```

Full documentation of the options available can be seen by running:

```Shell
python manage.py create_instance -h
```

# Step 11: Visit your map!

Logging in to the OTM page you loaded in step 9 should display the "My Account" page, containing a link to the tree map you just created. Clicking the link should show a treemap like this:

[[images/treemap_example.png]]

# Step 12: Add a test tree

Click the map's "+" button 7 times to zoom in to the center of your map. Click the "Add a Tree" button and follow the prompts to choose location, species, and diameter. After clicking "Done" in the final step you should see a green dot at the location you chose, verifying that the OTM tiler is working correctly. In addition, if your map is in the continental United States you should see ecobenefits displayed in the right sidebar, verifying that the OTM ecoservice is working.

Congrats!

# Troubleshooting

Possibly-useful log files:
```
/var/log/otm-unicorn.log
/var/log/celery.log
/var/log/tiler.log
/var/log/ecoservice.log
