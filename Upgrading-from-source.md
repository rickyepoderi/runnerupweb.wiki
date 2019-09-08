## Backup current data

Backup the current data and the database.

    # cd /var/www/
    # tar zcvf /backup/runnerupweb-0.1.0.tgz runnerupweb
    # mysqldump -u runnerupweb -p runnerupweb > /backup/YYYYMMDD.runnerupweb.sql

## Update files from github

Now it is the moment to upgrade the files in the installation. Just backup your `config.ini`:

    # cp common/config.ini common/config.ini.ORIG

Revert the config file to not have conflicts and pull the new data (checkout the specific tag for the version if desired):

    # git revert common/config.ini
    # git pull
    # git checkout tags/<tag_new_version>

Re-apply the changes in your `config.ini` into the new configuration file. This step is manual, all the changes performed before should be done again (store directory, debug level,...).

## Update PHP dependencies from composer

Update the composer to get the new versions used:

    # composer update

## Update the NPM dependencies

Remove the node directory and install again:

    # rm -rf node_modules
    # npm install
    # ./node_modules/.bin/webpack index.js --mode=production

### Update the database to the new version

    # php database.php status
    Database version: 0.1.0
    Application version: 0.2.0
    Upgrade needed
    
    # php database.php upgrade
    Upgrade done
