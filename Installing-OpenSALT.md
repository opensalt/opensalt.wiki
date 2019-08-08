The following document outlines the steps to install OpenSALT on *nix-based operating systems. This document assumes you have read and are compliant with the [minimum requirements](Home) for OpenSALT. Where necessary, divergent processes for different operating systems are noted. 

## Install Docker and Docker Compose, First

* Install Docker from [here](https://www.docker.com/products/docker)
* Install Docker Compose from [here](https://docs.docker.com/compose/install/)

## Clone OpenSALT into your dev environment:
`git clone https://github.com/opensalt/opensalt.git` 

## Automatic Installation:
__Note:__ These directions are not to be followed.

> __Note:__ Ubuntu 18.04 users may find that automatic installation isn't possible for them because of permissions issues with created files.

> OpenSALT comes pre-loaded with batch scripts that can largely automate the process of setting up OpenSALT on your server. Run the following command to attempt automatic installation:
`./local-dev/initial_dev_install.sh`

> _The **initial_dev_install.sh** command creates an initial super admin "**admin**" with password "**secret**"_


## Manual Installation:

1. Copy the required configuration files for the application from the distribution examples provided. For convenience, you can also create a shortcut to the .env file for future development:
  ```
  cp docker/.env.dist docker/.env
  cp docker/docker-compose.dev.yml docker/docker-compose.yml

  ln -s docker/.env .env
  ```

2. Next, edit the `.env` file to set the correct configuration settings for your server.
  - See [the configuration page](Configuring-OpenSALT) for more instruction.
  - The `PORT` specified is what is used in step 7 below

3. Start the servers:
  ```
  make up
  ```

4. Verify that all three servers have started:
  ```
  cd docker
  docker container list
  ```
  You should see output similar to the following:
  ```
  CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS              PORTS                  NAMES
1cebeeb6b041        opensalt/nginx:1.16-alpine   "/run.sh"                9 seconds ago       Up 7 seconds        0.0.0.0:3000->80/tcp   cftf_nginx_1
3b368a9b3d77        opensalt/php:7.3-fpm         "docker-php-entrypoi…"   10 seconds ago      Up 9 seconds        9000/tcp               cftf_phpfpm_1
c304c368eb36        percona:5.7                  "/docker-entrypoint.…"   11 seconds ago      Up 10 seconds       3306/tcp               cftf_db_1
  ```
4a. If the server with the name `cftf_db_1` is not listed, you most likely need to set permissions for the cache and mysql directories:
  ```
  chmod -R 777 docker/data/mysql
  chmod -R 777 var/cache
  ```
4b. Repeat steps #3 and 4 as necessary.

5. Next, install the libraries configured by Composer and Yarn with this function:
  ```
  make force-build
  ```
  * Linux users should note that a new user group, `docker`, has been created. The user that will interact with the Docker service will need to be in this group.
`usermod -g docker $USER`
  * Linux users also set the MySQL folder permissions: `chmod -R 777 docker/data/mysql`
  * Linux users should set the cache directory permssions: `chmod 777 var/cache`
  

6. Run the database migration script:
  ```
  make migrate
  ```

7. Browse to [http://127.0.0.1:3000/app_dev.php/](http://127.0.0.1:3000/app_dev.php/) and you shoud see the initial OpenSALT view, with debug turned on
  - Note that the port here should be the value of `PORT` in the `.env` file (default being 3000)

8. If you have run these manual tasks, you will also need to create the administrative account and password for the system:

9. To create an organization use `./bin/console salt:org:add [organization name]`
  
10. To create a user: `./bin/console salt:user:add [username] [--password="secret"] [--role="rolename"]`
   * Note that "super-admin" is the proper user role for administrative accounts.
   * Note that you MUST add the organization BEFORE adding the user. Failure to do so will leave you stuck in the batch process with no exit.
