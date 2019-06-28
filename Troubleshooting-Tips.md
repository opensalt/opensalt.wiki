# Troubleshooting

`Fatal error: Uncaught RuntimeException: Unable to create the cache directory (/var/www/html/var/cache/prod)` usually indicates the permissions on the filesystem need to be fixed.

You can do a quick fix using
* `sudo chmod -R 777 var/cache var/logs`
* or `cd docker; docker-compose -f docker-compose.tools.yml run phpcli chmod -R 777 var/cache var/logs`

from the top directory in the repository.