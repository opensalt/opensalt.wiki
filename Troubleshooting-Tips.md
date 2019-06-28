# Fatal error: Uncaught RuntimeException: Unable to create the cache directory (/var/www/html/var/cache/prod) 
This usually indicates the permissions on the filesystem need to be fixed. You can do a quick fix using one of the following two methods:
1. `sudo chmod -R 777 var/cache var/logs`
2. `cd docker; docker-compose -f docker-compose.tools.yml run phpcli chmod -R 777 var/cache var/logs`

from the top directory in the repository.