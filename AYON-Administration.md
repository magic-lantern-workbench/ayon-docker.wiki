This page provides information on how to administer the AYON Servers.

# AYON Docker Administration

## Cleanup, Pruning and Clearing Docker Caches

Generally its along the lines of "docker buildx prune". Where _buildx_ is the container, image, etc. Just be sure not to blow your volumes away unless you are truly starting over!

Run "docker system prune -a" on development machine as part of digital hygiene procedure. It tells you what it is going to delete (unused things). Make sure to keep stuff you want to keep running.

## Dump Entire Database

`````
docker compose exec postgres pg_dump -U ayon > backup.sql
`````

## Backing Up and Restoring

Source: https://discord.com/channels/517362899170230292/611571347058982927/1187432211067183174

1. run "docker compose exec postgres pg_dump -U ayon > backup.sql" to create database dump
2. copy "storage/docker-compose.yml" and "backup.sql" to the new machine
3. run "docker compose up postgres" on the new machine to start only the database (if you run the entire stack, it will be populated with defaults, we want to keep it empty for now)
4. run "docker compose exec -T postgres psql -U ayon ayon < backup.sql" to restore the backup
5. start everything using "docker compose up"

This method also allows upgrading the database server. If you dump the db storage and restore it on the target machine, you need to use the same **postgres** version, while using pg_dump converts everything in the database to a huge list of sql queries, which you can run on a newer postgres database.

### Windows Troubleshooting

Note: The exact commands may differ on Windows see [here](https://discord.com/channels/517362899170230292/563751989075378201/1262795946081648700) for a **Powershell** example:

If you are struggling with re-directions like "docker compose exec postgres pg_dump -U ayon > backup.sql".

In Powershell on Windows it is "docker compose exec postgres pg_dump -U ayon | Out-File backup.sql".

And the other way around like "docker compose exec -T postgres psql -U ayon ayon < backup.sql".

In Powershell on Windows it is "powershell cat backup.sql | docker compose exec -T postgres psql -U ayon ayon".

# Clobber Containers and Volumes

To truly start AYON from scratch, you must remove both the active Docker containers and the underlying Docker volumes that store the database and addon caches.

`````
 docker compose down -v
[+] down 5/5
 ✔ Container ayon-docker-server-1   Removed                                                                                    1.1s 
 ✔ Container ayon-docker-postgres-1 Removed                                                                                    0.2s 
 ✔ Container ayon-docker-redis-1    Removed                                                                                    0.3s 
 ✔ Volume ayon-docker_db            Removed                                                                                    0.0s 
 ✔ Network ayon-docker_default      Removed
`````

The **-v** flag is critical here, as it forces the removal of named volumes.

## Explicitly Remove Orphaned Data

`````
docker volume rm ayon-docker_postgres-data ayon-docker_ayon-addons
`````

>[!Note]
> Adjust the volume names if you customized them in your _docker-compose.yml_ file

## Prune Dangling Images and Caches

>[!Warning]
> This will remove:
>  - all stopped containers
>  - all networks not used by at least one container
>  - all anonymous volumes not used by at least one container
>  - all images without at least one container associated to them
>  - all build cache

`````
docker system prune -a --volumes
`````

## Troubleshooting

### Unable to Login as admin

If you can't login as admin/admin from the Web UI after re-building the containers from scratch, try running setup from the ayon-docker project directory.

`````
$ make setup
docker compose exec -T server python -m setup - < settings/template.json
INFO    __main__                   | Starting setup
DEBUG   setup.database             | Applying 12 database migrations
INFO    setup.template             | Force install requested
INFO    setup.template             | Reading setup file from stdin
DEBUG   setup.users                | Creating password for user admin
INFO    setup.users                | Saving user admin
DEBUG   setup.users                | Creating api key for user service
INFO    setup.users                | Saving user service
SUCCESS __main__                   | Setup is finished

Reloading the server...
`````