# The Development Process
The basic organization of and development lifecycle of a project which uses Docker global settings to configure a Symfony application may look unfamiliar to many seasoned PHP developers. Because global variables need to be updated in the local .env file for your development environment, then passed into Docker to make them available for injection into Symfony objects, this cycle begins to look a bit more like a "compiled" language in terms of the process. For this reason, this document was created to ease the transition for developers curious about the OpenSALT process and the IMS Global Learning Consortium® CASE™ Specification.

## Key Configuration Files
1. Developers should familiarize themselves with the configuration file `/docker/docker-compose.yml`. Among its other uses, this file defines the global variables that live within the Docker containers, and in the context of OpenSALT, further defines configuration options for the custom functioning of any instance of OpenSALT. Any variable defined in this file can have it's value assigned in the `.env` file.
2. Developers should also review the `config/services.yaml` file. This file contains the logic required for automatic variable injection within the Symfony suite. Values defined in the `docker-compose.yml` file can be used here to inject them automatically into the service classes your application requires.
3. Finally, the `.env` file that lives in the root of your project is used to define global variables within Docker and by extension, modifies the configuration of the application. Note that any key/value pair added here _must_ have a companion global variable in `docker-compose.yml`. 

## Development Mode: Using the `app_dev.php` Front Controller

In order to use `/app_dev.php/...` you will need to ensure that the appropriate environment variable(s) are set when starting the docker containers in the `docker/.env` file.

* **ALLOW_LOCAL_DEV** - set to allow using the development front controller from a non-routable IP address.
* **ALLOW_EXTERNAL_DEV_IPS** - set to a comma separated list of IP addresses to allow those addresses to have access to the development front controller.
* **DEV_COOKIE** - set to a secret value, then as a super user you can go to `/dev/cookie` on the site and a cookie will be set on the browser.  As long as the cookie is passed with the correct value the browser will be able to access the development front controller.

## Development and Refreshing the Environment
Owing in large part to the above configuration files, development for OpenSALT requires a bit more work in order to see successful changes. Variables may need to be reloaded into Docker, databases may need updating, caches may require clearing before you can see your changes. Below are a list of operations and their basic definitions, which you will find are necessary to develop for OpenSALT:

1. `make down;make up` This set of commands first shuts down, then pulls and reinstantiates your Docker containers. Use this function to load changed .env config variables into the system or any other instance where reloading the containers makes sense. _Developers should review the `Makefile` file in the root of the repository for more Make commands_
2. `./bin/update.sh` This command performs a number of different operations in a single batch:
   * Deletes the cache files
   * Installs and updates Composer libraries
   * Installs and updates Node modules
   * Compiles Javascript libraries using [Symfony Encore](https://symfony.com/doc/current/frontend.html)
   * Runs migration operations on the database.
4. `rm -rf ./var/cache/prod/*;rm -rf ./var/cache/dev/*;` You may find that, depending on your setup, you may need to remove the cache files manually.
5. `make cc` Clears caches.
6. `make composer-install` Install Composer libraries.
7. `make yarn-install` Install Node dependencies
