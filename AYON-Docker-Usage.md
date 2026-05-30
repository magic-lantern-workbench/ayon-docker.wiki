This page describes how build and use AYON using Docker on a Ubuntu 22.04.5 LTS Linux platform.

# Dependencies

See [Docker Installation](https://github.com/magic-lantern-workbench/ayon-docker/wiki/Docker-Installation) for Docker dependency instructions.

# Details

To deploy a local AYON Server, you may clone the [ayon-docker repository](https://github.com/ynput/ayon-docker) and start the server via Docker Compose commands:

`````
git clone https://github.com/magic-lantern-workbench/ayon-docker.git
cd ayon-docker
docker compose up -d --build
`````

This sets up all the necessary containers to run AYON locally. It also creates a Volume, _ayon-docker-db_, used for Server configuration and customization. If successful, you should see

`````
$ docker compose up -d --build
[+] up 61/62
[+] up 67/67is:alpine      Pulled                                                                                              7.1s 
 ✔ Image redis:alpine               Pulled                                                                                     7.1s 
 ✔ Image ynput/ayon:latest          Pulled                                                                                    11.7s 
 ✔ Image postgres:15                Pulled                                                                                     8.9s 
 ✔ Network ayon-docker_default      Created                                                                                    0.0s 
 ✔ Volume ayon-docker_db            Created                                                                                    0.0s 
 ✔ Container ayon-docker-redis-1    Created                                                                                    0.5s 
 ✔ Container ayon-docker-postgres-1 Healthy                                                                                    6.3s 
 ✔ Container ayon-docker-server-1   Created 
`````

## Web User Interface

After setup, you can access the server at http://localhost:5000/.
See ([AYON Server Local Deployment](https://help.ayon.app/en/help/articles/2293963-ayon-server-local-deployment)) for more information.

>[!Note]
> On initial start-up Ynput attempts to up-sell its "Ynput Cloud" service. Let's skip that and proceed to configure a local server.
> Create an Administrative user and skip all the other prompts to automate the configuration.

After creating an administrative user, you should be directed to the Home Bundles tab:

<img width="1617" height="1001" alt="Ayon_Home-Bundles_20260107" src="https://github.com/user-attachments/assets/9df70bee-3f8d-462c-b782-1358de5cf427" />

## Windows Instructions

On Windows, Docker Desktop with WSL is required. You may need to edit the _docker-compose.yml_ to comment out the line mapping _/etc/localtime_. See ([Windows-specific notes](https://help.ayon.app/en/help/articles/2293963-ayon-server-local-deployment#windows)).

## MacOS Instructions

On Mac, if port 5000 is in use (common due to AirPlay Receiver), you can change the port in the _docker-compose.yml_ or disable AirPlay Receiver to avoid conflicts. See ([Mac port issue](https://help.ayon.app/en/help/articles/2293963-ayon-server-local-deployment#mac)).

# Configuration

For configuring AYON Docker, environment variables can be set either in a **.env** file or under the environment section of the _docker-compose.yml_. After changes, rebuild the containers with:

`````
docker compose up -d --build
`````
You should see the following docker containers start up:

`````
docker compose up -d --build
WARN[0000] No services to build                         
[+] up 4/4
 ✔ Network ayon-docker_default      Created                                                                                    0.0s 
 ✔ Container ayon-docker-redis-1    Created                                                                                    0.1s 
 ✔ Container ayon-docker-postgres-1 Healthy                                                                                    5.9s 
 ✔ Container ayon-docker-server-1   Created  
`````

See ([AYON Docker Configuration Options](https://help.ayon.app/en/help/articles/4287499-ayon-docker-configuration-options)) for more details.

## Install Addons

In order to do anything with AYON, you will need to install addons. The **ayon-core** addon is required.

See the following pages for detailed information on each addon:

* [ayon-core Addon](https://github.com/magic-lantern-workbench/ayon-docker/wiki/AYON-Addons#ayon-core-addon)

## Install Dependencies

Addons have dependencies that also need to be installed on the AYON server.

See the following pages for detailed information on each addon dependencies:

 * [ayon-core Dependencies](https://github.com/magic-lantern-workbench/ayon-docker/wiki/AYON-Dependencies#ayon-core-dependencies)

# Monitoring Resource Usage

To monitor resource usage of the AYON Docker containers, you can run:

`````
docker stats
`````

This command gives you live metrics such as CPU, memory, and network I/O usage.
See ([AYON Server Provisioning](https://help.ayon.app/en/help/articles/4089565-ayon-server-provisioning#how-to-monitor-resources-used-by-ayon-server)) for more details.

# Update Docker Containers

To update the AYON server Docker containers to the latest version, use:

`````
git pull origin main
docker compose pull
docker compose up -d --build
`````

>[!Note]
> Don’t forget to backup first. See ([How to Update Your AYON Server](https://help.ayon.app/en/help/articles/3808641-how-to-update-your-ayon-server)).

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

Note: Adjust the volume names if you customized them in your _docker-compose.yml_ file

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

# Additional AYON Services

You can also run additional AYON services in Docker, such as the AYON Service Host (ASH), which manages addon services through Docker containers and requires access to Docker socket (**/var/run/docker.sock**). See ([AYON Service Host (ASH)](https://help.ayon.app/en/help/articles/7620452-ayon-service-host-ash)).