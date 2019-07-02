## Install Docker and Docker Compose, First
Install Docker from [here](https://www.docker.com/products/docker)
and Docker Compose from [here](https://docs.docker.com/compose/install/)

## Clone the OpenSALT project into your development environment:
`git clone https://github.com/opensalt/opensalt.git`; 

## Automatic Installation:
OpenSALT comes pre-loaded with batch scripts that can largely automate the process of setting up OpenSALT on your server. Run the following command to attempt automatic instalation:
`./local-dev/initial_dev_install.sh`

## Manual Installation:

1. Create env file and docker-compose file
  ```
  cp docker/.env.dist docker/.env
  ln -s docker/.env .env

  ln -s docker-compose.dev.yml docker/docker-compose.yml
  ```

2. Edit docker/.env and set desired values
  - See [the configuration page](Configuring-OpenSALT) for more instruction.
  - The `PORT` specified is what is used in step 7 below

3. Start the application
  ```
  make up
  ```
    * To stop the application

    ```
    make down
    ```

4. Install libraries with composer/yarn and build application
  ```
  make force-build
  ```
  * Linux users should note that a new user group, `docker`, has been created. The user that will interact with the Docker service will need to be in this group.
  * Linux users also set the MySQL folder permissions: `chmod -R 777 docker/data/mysql`
  * Linux users should set the cache directory permssions: `chmod 777 var/cache`
  

5. Run database migrations
  ```
  make migrate
  ```

6. [http://127.0.0.1:3000/app_dev.php/](http://127.0.0.1:3000/app_dev.php/) should show the initial screen with debug turned on
  - Note that the port here should be the value of `PORT` in the `.env` file (default being 3000)
  
7. If you have run these manual tasks, you will also need to create the administrative account and password for the system:`./bin/console salt:user:add admin Unknown --password=secret --role=super-user`
8. To create an organization use `./bin/console salt:org:add [organization name]`
9. To create a user use `./bin/console salt:user:add [username] [--password="secret"] [--role="rolename"]`

_The *initial_dev_install.sh* command creates an initial super admin "admin" with password "secret"_