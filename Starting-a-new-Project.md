## Setup Steps
//TODO configuring the repo
configure
- deploy script
- build.xml (project name, project description, documentation task)
- controller.php
- Vagrantfile hostname
- deploy script
- hardcoded dev path in test files
- oath token?
- local config (contact)?
- config file location?
- config values
- routes
- CI setup
- email

## Overview
This guide documents how to get started with this seed to stand up an API backend.

## Project Setup

### Cloning (Evergreen Build)
Using Git's distributed nature, new projects can add this project as an "upstream" remote and merge or cherry pick in new features, bug fixes, improvements, etc as this project matures.  Below would be the following steps for starting from a new bare repo
```bash
# make sure you are starting in your repos directory

# set the seed as an upstream and pull latest changes
$ git remote add upstream git@github.com:thegreenhouseio/php-api-seed.git
$ git fetch upstream

# switch to your desired "target" branch, e.g. master, develop, etc
# and pull the latest in
$ git checkout <branch>
$ git merge upstream/master --allow-unrelated-histories

# commit your changes
$ git commit -a -m "init commit, in sync with upstream"
$ git push origin <branch>
```

To keep up to date, just fetch again from upstream, and `merge` or `cherry-pick` in the desired changes.

### Repo Configuration
1. README.md
- project name and overview
1. Vagrantfile
- hostname
1. bin/
- configure `$DEPLOY_DIR` if needed


README, project name, etc

### Configuration
ini files

## Production
All the steps

### Ubuntu (server)

### PHP

### Apache

### MySQL





### Environment Configuration
The application expects the following files to be deployed to the webroot
* config.ini
* as-api.phar
* controller.php

In some form or another, the environment should have some sort of rewriting / proxying of requests for the API to pass 
to _controller.php_.  This is a common feature of webservers like Apache and Nginix.  A basic example for Apache would
be
```
<Directory /var/www/html>               
    Options Indexes FollowSymLinks MultiViews
    AllowOverride All
    Order allow,deny
    allow from all
   
    RewriteEngine On
                  
    RewriteCond %{HTTP:Authorization} .+
    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
    RewriteCond $1 ^api\/
    RewriteRule ^(.*) controller.php [L,PT]
   
    FallbackResource /index.html
</Directory>
```

### App Config (ini)
`config-bootstrap.ini` contains the initial configuration needed for the application, and should be deployed in the
webroot, configured accordingly, and renamed to `config.ini`.  (This is done automatically when developing locally)
- _env_config_ini_path_  - path to env config for application.


*It is highly recommended that the config-{env}.ini file be located outside the webroot*

### Env Config (ini)
`config-env.ini` path should be configured in `config-bootrap.ini` (see above).  When deployed, the file should be
renamed to `config-env.ini`  (This is done automatically when developing locally)

*Note:* The actual environment specific ini files are not tracked in version control

- _db.host_ - the hostname for the database (i.e. localhost, 127.0.0.1)
- _db.name_ - name of the database for the application
- _db.user_ - the user to connect to the DB as
- _db.password_ - the password for the db user
- _runtime.displayErrors_ - display runtime errors or not (i.e. on or off)
- _session.domain_ - the domain the app is running under (i.e. www.analogstudios.net)

**note: SENSITIVE CREDENTIALS SHOULD NOT BE COMMITTED TO THE REPO!  DB BACKUPS ARE ONLY FOR LOCAL TESTING, RDS SHOULD
PRESERVE ALL BACKUPS***

### Database
The application database is hosted in AWS [RDS].  All the relevant _sql_ backup and patch files are included in the
_src/sql_ directory.  For each release, an incremented sql file is expected such that it can be run on the prod database
for when a schema change is made.  When a release happens, the current production database should be backed (primary
to keep the Vagrant created test databases current with production).

**note: SENSITIVE CREDENTIALS SHOULD NOT BE COMMITTED TO THE REPO!  DB BACKUPS ARE ONLY FOR LOCAL TESTING, RDS SHOULD
PRESERVE ALL BACKUPS***

[RDS]: https://aws.amazon.com/rds/
