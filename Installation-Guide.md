This page is a work in progress and will be updated soon. This guide assumes use of Ubuntu 12.04.

# Step 1: Install basics.

The vast majority of commands in this guide require superuser permissions. If you're comfortable, go ahead and `sudo su` to change to the root user to save yourself some repetitive sudo'ing.

```Shell
apt-get update
apt-get install python-setuptools python-software-properties
easy_install pip #the pip Python package manager must be installed with easy_install! Important!
pip install virtualenv #then the virtualenv package must be installed with pip, also important
apt-get install git
```

# Step 2: Install the PostgreSQL database and PostGIS

```Shell
apt-get install postgresql postgresql-server-dev-9.1 postgresql-contrib
apt-get install build-essential libxml2-dev libgeos-dev libproj-dev libgdal1-dev libpq-dev python-dev

#download and compile PostGIS:

mkdir -p /usr/local/postgis/download
cd /usr/local/postgis/download
wget http://postgis.org/download/postgis-2.0.1.tar.gz
tar -xzf postgis-2.0.1.tar.gz
cd postgis-2.0.1
./configure --without-topology
make
make install
```

Now we need to restart Postgres, and and create a user, database, and extensions for OTM2 to use. This will need to be done in the psql prompt as the "postgres" system user.

```Shell
service postgresql restart
su postgres
psql
```

The following commands should be done in the psql prompt:

```SQL
CREATE USER pick_an_otm_username SUPERUSER PASSWORD ‘pick_a_password’; --Use superuser for django tests to work, but don’t use this if you're not building a development environment. Otherwise, use “ENCRYPTED” in place of "SUPERUSER".
\c template1; --connect to the template database to add the hstore extension
CREATE EXTENSION IF NOT EXISTS hstore; #must be created in template1
CREATE DATABASE pick_an_otm_db_name OWNER pick_an_otm_username; --the actual database 
\c otm
CREATE EXTENSION IF NOT EXISTS postgis; --The PostGIS extension *must* be created in the OTM database, and NOT the template1 database. Django tests try to create postgis in the template db and will fail if it’s already there
\q
```