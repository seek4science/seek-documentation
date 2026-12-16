---
title: Upgrading SEEK
description: Step-by-step guide to upgrading between versions incrementally with backup recommendations.
redirect_from: "/upgrading.html"
---

If you have an existing SEEK installation, and you haven't done so already,
please take a moment to fill out our very short, optional [SEEK Registration
Form](http://www.seek4science.org/seek-registration). Doing so will be very useful
to us in the future when we try and raise further funding to develop and
support SEEK and the associated tools.

**Always backup your SEEK data before starting to upgrade!!** - see the
[Backup Guide](backups).

**If you are running using Docker Compose**, then please follow the steps there - [Upgrading between versions](docker/docker-compose#upgrading-between-versions)

**If you are upgrading to version 1.19.0 or later**, SEEK now requires Redis, which needs to be set up and running
before upgrading - see [Setting up Redis](setting-up-redis). If you use Docker Compose, the updated
_docker-compose.yml_ includes Redis, but you need the new _docker/redis.env_ file and a new volume - see
[Upgrading between versions](docker/docker-compose#upgrading-between-versions).

**If you are upgrading to version 1.19.0 or later**, SEEK now requires Solr 9, and the existing Solr 8 index cannot be reused.
If you run Solr directly or using our Docker scripts, Solr needs upgrading and the index rebuilding - see
[Upgrading from Solr 8 to Solr 9](setting-up-solr#upgrading-from-solr-8-to-solr-9). If you use Docker Compose, the updated
_docker-compose.yml_ uses the new _fairdom/seek-solr_ image, and the Solr data volume needs recreating - see
[Upgrading from Solr 8 to Solr 9](docker/docker-compose#upgrading-from-solr-8-to-solr-9).

**You should always upgrade between minor (1.X) versions incrementally**, i.e:

1.12.x --> 1.13.x --> 1.14.x --> 1.15.x,

rather than jumping directly between versions otherwise some upgrade steps may be missed.

This guide assumes that SEEK has been installed following the [Installation
Guide](install). It assumes it is a production server that is
being updated, and that commands are run from the root directory of the SEEK
application.


### Identifying your version

The version of SEEK you are running is shown at the bottom left, within the
footer, when viewing pages in SEEK.

You can also tell which version you have installed by looking at the
*config/version.yml* file, so for example version 0.13.2 looks something like:

    major: 0
    minor: 13
    patch: 2


### Upgrading between patch versions (e.g. between 1.14.0 and 1.14.1) 

When upgrading between patch versions, it should only be necessary to run 
    
    bundle install
    bundle exec rake seek:upgrade 

## Steps to upgrade from 1.17.x to 1.18.x


### Set RAILS_ENV

**If upgrading a production instance of SEEK, remember to set the RAILS_ENV first**

    export RAILS_ENV=production

### Stopping services before upgrading

    bundle exec rake seek:workers:stop 

### Getting the upgrade

The steps to fetch the upgrade will be different depending on whether it was originally installed directly
from GitHub or via a downloaded tarball.

#### Updating from GitHub

If you have an existing installation linked to our GitHub, you can fetch the
files with:

    git fetch
    git checkout v1.18.3

#### Updating using the tarball

You can download the file from
<https://github.com/seek4science/seek/archive/v1.18.3.tar.gz> You can
unpack this file using:

    tar zxvf seek-1.18.3.tar.gz
    mv seek seek-previous
    mv seek-1.18.3 seek
    cd seek/

and then copy across your existing filestore and database configuration file
from your previous installation and continue with the upgrade steps. The
database configuration file you would need to copy is _config/database.yml_,
and the filestore is simply _filestore/_

### Update Python version

First, read and store the current required Python version in an environment variable

    export PYTHON_VERSION=$(cat .python-version)

Then install that Python version and other required packages

    sudo apt install python${PYTHON_VERSION}-dev python3-pip python${PYTHON_VERSION}-venv 

Then ensure pip is up-to-date, and install the Python dependencies

    python${PYTHON_VERSION} -m ensurepip --upgrade --default-pip && \
    python${PYTHON_VERSION} -m pip install -r requirements.txt

### Upgrading Ruby

It is necessary to upgrade to Ruby 3.3.10. If you are using [RVM](https://rvm.io/) (according to the [Installation Guide](install) )you should be prompted to install during the standard installation steps that follow.
If you are not prompted you can install with the command:

    rvm install $(cat .ruby-version)

### Apply an updated Apache Solr configuration

This version includes an improved Solr configuration for either running a direct Solr installation or via Docker.

To benefit from the improvements see [Updating the Solr Configuration](setting-up-solr#updating-the-solr-configuration) for details.

### Doing the upgrade

After updating the files, the following steps will update the database, gems,
and other necessary changes. Note that seek:upgrade may take longer than usual if you have data stored that points to remote
content.

    cd . # this is to allow RVM to set the correct ruby version
    gem install bundler
    bundle install
    bundle exec rake seek:upgrade
    bundle exec rake assets:precompile # this task will take a while

### Update Cron Services

SEEK requires some cron jobs for periodic background jobs to run. To update these run:

    bundle exec whenever --update-crontab

### Restarting background job services

    bundle exec rake seek:workers:start
 
### Final notes

If you encounter any problems with loading gems (likely _stringio_ or _strscan_) when running with Passenger, add the following to your Apache configuration:

     PassengerPreloadBundler on

more details at [PassengerPreloadBundler](https://www.phusionpassenger.com/docs/references/config_reference/apache/#passengerpreloadbundler)

If using Nginx, the setting is 

     passenger_preload_bundler on;

more details at [passenger_preload_bundler](https://www.phusionpassenger.com/docs/references/config_reference/nginx/#passenger_preload_bundler)


---
    
## Earlier upgrade notes

For details of how to upgrade between earlier versions please visit
[Upgrades between earlier versions](earlier-upgrades)
