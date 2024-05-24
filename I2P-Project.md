[I2P](https://geti2p.net/en/) is a universal anonymous network layer. All communications over I2P are anonymous and end-to-end encrypted, participants don't reveal their real IP addresses. I2P allows people from all around the world to communicate and share information without restrictions.

I2P client is software used for building and using anonymous I2P networks. Such networks are commonly used for anonymous peer-to-peer applications (filesharing, cryptocurrencies) and anonymous client-server applications (websites, instant messengers, chat-servers).

We are to use [i2pd](https://i2pd.readthedocs.io/en/latest/) (I2P Daemon), a full-featured C++ implementation of the I2P client, as a Tor network complement. We'll use the [official docker image](https://hub.docker.com/r/purplei2p/i2pd) for the installation.

**❗ To follow this section, log in to your node as `admin` user via Secure Shell (SSH) and access the project's home:**

```
$ cd apps/mobybolt
```

# Prepare

Create the tor directory:

```
$ mkdir i2p
```

## Prepare the environment

Edit the `.env` file and append the following content to the end:

```
$ nano .env
```

```dotenv
# i2p
I2P_VERSION=latest-release
I2P_ADDRESS=172.16.21.3

```

:bulb: In this file:
1. we define the `I2P_VERSION` as the latest (stable) available;
2. we define a static address for the container.

## Prepare the Docker Compose file

Create the Docker Compose file and populate it with the following content:

```
$ nano i2p/docker-compose.yml
```

```MiniYaml
services:
  i2p:
    container_name: ${COMPOSE_PROJECT_NAME}_i2p
    expose:
      - "2827" 
      - "4444"
      - "4447"
      - "7070"
      - "7650"
      - "7654"
      - "7656"
    image: purplei2p/i2pd:${I2P_VERSION}
    networks:
      default:
        ipv4_address: ${I2P_ADDRESS}
    restart: unless-stopped
    stop_grace_period: 30s
    volumes:
      - i2p-data:/home/i2pd/data/
  
volumes:
  i2p-data:

```

:bulb: In this file:
1. we pull the i2pd `image`;
2. we define the `restart` policy of the container in case of failures;
3. we provide the container with the `I2P_ADDRESS` static address;
4. we provide the container with a [volume](https://docs.docker.com/storage/volumes/) named `mobybolt_i2p-data` to store persistent data.

## Link the Docker Compose File

Edit the main Docker Compose file and link the tor docker compose file in the `include` section:

```
$ nano docker-compose.yml
```

The file should look like this:

```MiniYaml
include:
  - ...
  - i2p/docker-compose.yml
```

**:warning: Be very careful to respect the indentation. Yaml is very sensitive to this! :warning:**

## Test the Docker Compose File

Run the following command and check the output:

```
$ docker compose config --quiet && printf "OK\n" || printf "ERROR\n"
> OK
```

:bulb: If the output is not `OK`, check the error reported... Maybe some wrong indentation in the yaml files?

# Run

Run the following command and check the output:

```
$ docker compose up -d i2p
> ...
> [+] Running 2/2
> ✔ Volume "mobybolt_i2p-data"  Created
> ✔ Container mobybolt_i2p      Started
```

Check the container status:

```
$ docker ps | grep i2p
> a4a08ef0cc73   purplei2p/i2pd:latest-release   "/entrypoint.sh"         55 seconds ago   Up 54 seconds            2827/tcp, 4444/tcp, 4447/tcp, 7070/tcp, 7650/tcp, 7654/tcp, 7656/tcp   mobybolt_i2p
```

:information_source: If not already present, docker will also create the `mobybolt_i2p-data` volume. You can check for it with the command:

```
$ docker volume ls | grep i2p
> local     mobybolt_i2p-data
```

# Upgrade

To update i2p, try downloading a new version from GitHub with the command:

```
$ docker compose pull i2p
```

You can apply the new image by following the steps in the [Run](#run) section again.

If everything is ok, you can clear the old image by running the following command and typing `y` when prompted:

```
$ docker image prune
> WARNING! This will remove all dangling images.
> Are you sure you want to continue? [y/N] y
> ...
```

# Uninstall

Follow the next steps to uninstall tor:

1. Remove the container:
   ```
   $ docker compose down tor
   > [+] Running 2/1
   > ✔ Container mobybolt_tor  Removed
   > ...
   ```

2. Remove the image:
   ```
   $ docker image rm $(docker images | grep tor | awk '{print $3}')
   > Untagged: mobybolt/tor:0.4.8.11
   > Deleted: sha256:13afebf08e29c6b9a526a6e54ab1f93e745b25080add4e37af8f08bdf6cfbcc6
   ```

3. Clean the build cache:
   ```
   $ docker buildx prune
   > WARNING! This will remove all dangling build cache. Are you sure you want to continue? [y/N] y
   > ID                                              RECLAIMABLE     SIZE            LAST ACCESSED
   > 7r8ccrpq0g0e03deu2dh53ob6*                      true            9.69MB          19 minutes ago
   > ndrhcdo756vejnx17qm775t08*                      true            1.212kB         24 minutes ago
   > ...
   ```

4. Remove the volume (optional):
   ```
   $ docker volume rm mobybolt_tor-data
   > mobybolt_tor-data
   ```

5. Remove files and directories (optional):
   ```
   $ rm -rf tor
   ```
