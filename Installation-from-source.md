Notes about installation on Debian.

## Install necessary packages

The `runnerupweb` application is a typical LAMP (Linux Apache MySQL PHP) application. So you have to install the required packages (right now the app was testing with PHP 7.2, some packages can be missed).

    # apt-get install libapache2-mod-php7.2 php7.2-xml composer npm mariadb-server

Make sure you have `php7.2` as the default version in your system.

    # a2enmod php7.2  # disable previous PHP versions with a2dismod if necessary
    # update-alternatives --set php /usr/bin/php7.2
    # update-alternatives --set phar /usr/bin/phar7.2
    # update-alternatives --set phar.phar /usr/bin/phar.phar7.2
    # update-alternatives --set phpize /usr/bin/phpize7.2
    # update-alternatives --set php-config /usr/bin/php-config7.2

## Setup MySQL/MariaDB

Once you have configured initially the MariaDB server connect to it.

    $ mysql -u root -p

And create the database and the connecting user.

    MariaDB [(none)]> create database runnerupweb CHARACTER SET utf8;
    MariaDB [(none)]> create user 'runnerupweb'@'localhost' IDENTIFIED BY 'XXXXX';
    MariaDB [(none)]> grant all on runnerupweb.* to 'runnerupweb'@'localhost';

## Clone the repository

Inside the web pages directory clone the `runnerupweb` or the branch you need.

    # cd /var/www/
    # git clone https://github.com/rickyepoderi/runnerupweb.git
    # cd runnerupweb

If a specific version is needed you can use that tag.

    # git checkout tags/<tag_version>

Update the `common/config.ini` to fill your needs. typically the options for the database (`url` for example), logging directory and level and store directory for TCX activities need to be modified. For the store create a folder with proper apache permissions (option `[store] → directory` in the config file).

    # mkdir /var/www/runnerupweb/store
    # chown www-data:www-data /var/www/runnerupweb/store

## Setup PHP

Run the `composer` to download the needed PHP modules used outside system packages.

    # composer update

And initialize the database with the `database` command.

    # cd bin
    # php database.php init

## Setup npm

Finally the web part is developed using `npm` so prepare the javascript modules and create the bundle.

    # npm install 
    # ./node_modules/.bin/webpack index.js --mode=production

## Setup Apache

Finally configure your site to include the `runnerupweb` alias.

    Alias /runnerupweb/ "/var/www/runnerupweb/public/"
    <Directory "/var/www/runnerupweb/public">
        Require all granted
        AllowOverride None
    </Directory>

If using a distribution that incorporates `selinux` more configuration is needed. You need to provide read access to the `runnerupweb` directory and write permissions to the store and log directory.

## Initial application configuration

Now the `runnerupweb` should be available in your apache. Just go to the url `http(s)://<yourserver>:<yourport>/runnerupweb/` and login with the default `admin` user created by the database command (password `admin`). Go to user information and change initial password for `admin`. Click on user management and create a normal user.

If you have initial TCX files to upload use the `workout` command to upload the initial data. For example in my case.

    $ php workout.php upload -l ricky -p XXXXX -u https://venom.local/runnerupweb /var/www/owncloud/data/ricky/files/runnerup/2015/*
    $ php workout.php upload -l ricky -p XXXXX -u https://venom.local/runnerupweb /var/www/owncloud/data/ricky/files/runnerup/2016/*
    $ php workout.php upload -l ricky -p XXXXX -u https://venom.local/runnerupweb /var/www/owncloud/data/ricky/files/runnerup/2017/*
    $ php workout.php upload -l ricky -p XXXXX -u https://venom.local/runnerupweb /var/www/owncloud/data/ricky/files/runnerup/2018/*