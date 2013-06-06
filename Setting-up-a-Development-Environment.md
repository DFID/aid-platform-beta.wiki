## Prerequisites 

There are a few initial runtimes/environments that need to be available if you are setting up a standalone environment.  __This guide assumes we are setting this up on an Ubuntu box, other platforms will work but you'll need to adjust the scripts below__

- Java JDK (v1.6+) - Required for backend/admin systems and `migrator` script
- Ruby (~v1.9.3) & Gem & Bundler - Required for middleman and `world-bank migrator` scraprer
- NodeJS (v0.8) & NPM - Required for Tilestream (map serving) __Optional__

The libraries/tools that need installed on top (or alongside) of these runtimes include,

- MongoDB (v2.4+) - Stores aggregated data for building the site, may be going awaya
- Tilestream - NodeJS based Map Tile Server for Country Projects page
- Middleman - Ruby program for static site generation

## Setting up a new environment

### Apt-Get Setup

First things first we need to get the base OS into a good shape for doing our stuff.  This means updating `apt-get` and adding new repositories

    # update apt-get catalog
    sudo add-apt-repository ppa:git-core/ppa
    sudo apt-get update
     
    # install baseline tools
    sudo apt-get -y install curl build-essential openssl libssl-dev git-core unzip openjdk-6-jdk zlib1g-dev libopenssl-ruby1.9.1 libruby1.9.1 libreadline-dev libsqlite3-0 libsqlite3-dev python-software-properties git apache2 libapache2-mod-proxy-html
     
### Install Mongo

Adds the 10-gen mongo apt catalog and installs mongodb. Also locks the version.

    # install mongodb
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
    echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/10gen.list
    sudo apt-get update
    sudo apt-get -y install mongodb-10gen=2.4.3
    echo "mongodb-10gen hold" | dpkg --set-selections

### Install Ruby, RBEnv and Bundler

    # install ruby1.9.3 and rbenv
    cd
    git clone git://github.com/sstephenson/rbenv.git .rbenv
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    exec $SHELL
    mkdir -p ~/.rbenv/plugins
    cd ~/.rbenv/plugins
    git clone git://github.com/sstephenson/ruby-build.git
    rbenv install 1.9.3-p194
    rbenv rehash
    rbenv global 1.9.3-p194
     
    # install bundler
    gem install bundler
    rbenv rehash

### Install node.js and TileStream

    # install nodejs & npm
    sudo apt-add-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get -y install nodejs
     
    # install tilestream
    cd
    git clone https://github.com/mapbox/tilestream.git
    cd tilestream
    npm install

## Setting Up Application

Now we have the baseline set of tools and technologies installed we need to actually get the application setup

    # grab the source - you WILL be asked for a valid github username and password
    cd
    git clone https://github.com/DFID/aid-platform-beta.git
     
    # make directories for app assets
    mkdir ~/logs/
    mkdir ~/data/
    mkdir ~/www
     
    # setup apache2
    sudo rm -rf /var/www
    sudo ln -s ~/www /var/www
    sudo a2enmod headers
    sudo a2enmod proxy
    sudo a2enmod proxy_html
    sudo find /etc/apache2/sites-enabled/ -mindepth 1 -delete
    sudo cp -fr ~/aid-platform-beta/conf/aid-tracker /etc/apache2/sites-enabled/
    sudo cp -fr ~/aid-platform-beta/conf/httpd.conf /etc/apache2/
    sudo cp -fr ~/aid-platform-beta/conf/security /etc/apache2/conf.d/
    sudo mkdir -p /usr/local/etc/httpd/
    sudo cp -fr ~/aid-platform-beta/conf/users /usr/local/etc/httpd/
    sudo apache2ctl -k restart
     
    # run tilestream with maps folder
    ~/tilestream/index.js start --tiles=/home/vagrant/aid-platform-beta/src/tilestream/ >> ~/logs/tilestream.log 2>&1 &
     
    # this should not really be here, should be added somewhere else
    sudo cat >> ~/.bashrc <<DELIM
    export DFID_DATA_PATH=~/data/iati-xml
    export DFID_ELASTICSEARCH_PATH=~/data/elasticsearch
    export DFID_STATIC_FILE_PATH=~/www
    DELIM
    source ~/.bashrc
     
    # run the migrator to get initial cms data into mongo
    cd ~/aid-platform-beta/src/migrator
    ./sbt run
     
    # call world bank api to bring in base country data
    cd worldbank
    bundle install
    bundle exec ruby api.rb
     
    # run the site
    # cd ~/aid-platform-beta/src/platform
    # ./sbt start