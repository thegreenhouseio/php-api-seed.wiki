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
$ git merge upstream/master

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