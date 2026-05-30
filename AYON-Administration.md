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