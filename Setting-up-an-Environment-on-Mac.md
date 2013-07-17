Install jdk from
http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

Install homebrew using
ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"

Install Xcode and Xcode command line
Run commands
brew update
brew install mongo
brew install ruby

Installing Ruby, RBEnv and Bundler
Run commands
cd
git clone git://github.com/sstephenson/rbenv.git .rbenv
    ⁃    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    ⁃    echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    ⁃    exec $SHELL
    ⁃    mkdir -p ~/.rbenv/plugins
    ⁃    cd ~/.rbenv/plugins
    ⁃    git clone git://github.com/sstephenson/ruby-build.git
    ⁃    rbenv install 1.9.3-p194
    ⁃    rbenv rehash
    ⁃    rbenv global 1.9.3-p194

Installing bundler
    ⁃    gem install bundler
    ⁃    rbenv rehash

Download node.js
    ⁃    http://nodejs.org/download/

Installing tile stream using commands 
    ⁃    cd
    ⁃    git clone https://github.com/mapbox/tilestream.git
    ⁃    cd tilestream
    ⁃    npm install

Setting up app

Run commands -
    ⁃    cd documents
    ⁃    mkdir source
    ⁃    cd source
    ⁃    git clone https://github.com/DFID/aid-platform-beta.git

Starting mongo
Run commands
    ⁃    git clone https://github.com/kouphax/shell-scripts.git
Setup Environment Variables
Run commands
    ⁃    sudo cat >> ~/.bashrc <<DELIM
export DFID_DATA_PATH=~/data/iati-xml
export DFID_ELASTICSEARCH_PATH=~/data/elasticsearch
export DFID_STATIC_FILE_PATH=~/www
DELIM
source ~/.bashrc

Migrate Alpha Data and Scrape World Bank API
Run commands
cd into aid-platform/src/migrator
    ⁃    ./sbt run
    ⁃    cd worldbank
    ⁃    gem install json
    ⁃    bundle install
    ⁃    bundle exec ruby api.rb
Create Admin User
You need to create a admin user so you can log in
Run commands
    ⁃    cd ~/aid-platform-beta/scripts
    ⁃    ./bcrypt WHATEVER_YOU_WANT_THE_PASSWORD_TO_BE
    ⁃    ./createuser dfidadmin 'WHATEVER_BCRYPT_SPAT_OUT'

Run app
Run commands
    ⁃    cd aid-platform-beta/src/platform
    ⁃    ./sbt start


Log on to localhost:9000/admin
-----------
Downloads needed
Intellij
Sublimetext

Run command
    ⁃    brew install neo4j

NB:
Start mongo by itself 
Run commands
    ⁃    cd into shell-scripts 
    ⁃    run single node script



