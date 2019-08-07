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

1. To begin manually installing OpenSALT, first create a custom `.env` file where you will assign custom values to your application:
  ```
  cp docker/.env.dist docker/.env
  ln -s docker/.env .env

  ln -s docker/docker-compose.dev.yml docker/docker-compose.yml
  ```

2. Next, edit the `.env` file to set the correct configuration settings for your server.
  - See [the configuration page](Configuring-OpenSALT) for more instruction.
  - The `PORT` specified is what is used in step 7 below

3. At this point, we can temporarily start and stop the Docker containers for our application to check for errors. 

   * To start up our Docker containers, we use a `Makefile` function: `make up`
   * To stop the application, we use `make down`

4. Next, install the libraries configured by Composer and Yarn with this function:
  ```
  make force-build
  ```
  * Linux users should note that a new user group, `docker`, has been created. The user that will interact with the Docker service will need to be in this group.
`usermod -g docker $USER`
  * Linux users also set the MySQL folder permissions: `chmod -R 777 docker/data/mysql`
  * Linux users should set the cache directory permssions: `chmod 777 var/cache`
  

5. Run the database migration script:
  ```
  make migrate
  ```

6. Browse to [http://127.0.0.1:3000/app_dev.php/](http://127.0.0.1:3000/app_dev.php/) and you shoud see the initial OpenSALT view, with debug turned on
  - Note that the port here should be the value of `PORT` in the `.env` file (default being 3000)

7. If you have run these manual tasks, you will also need to create the administrative account and password for the system:

8. To create an organization use `./bin/console salt:org:add [organization name]`
  
9. To create a user: `./bin/console salt:user:add [username] [--password="secret"] [--role="rolename"]`
   * Note that "super-admin" is the proper user role for administrative accounts.
