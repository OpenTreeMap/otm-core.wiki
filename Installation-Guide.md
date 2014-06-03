This page is a work in progress and will be updated soon. This guide assumes use of Ubuntu 12.04.

# Step 1: Install basics.

The vast majority of commands in this guide require superuser permissions. If you're comfortable, go ahead and `sudo su` to change to the root user to save yourself some repetitive sudo'ing.

`apt-get update`
`apt-get install python-setuptools python-software-properties`
`easy_install pip #the pip Python package manager must be installed with easy_install! Important!`
`pip install virtualenv #then the virtualenv package must be installed with pip, also important`
`apt-get install git`