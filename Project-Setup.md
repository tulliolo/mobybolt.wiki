We create the base directory structure and files.

# Preparations

Log in to your node as `admin` user via Secure Shell (SSH).

Create the base directory structure and access it:

   ```
   $ mkdir -m 700 -p apps/mobybolt
   $ cd apps/mobybolt
   ```

# Create the env file

Create the base env file and populate it as follows:

   ```
   $ nano .env
   ```

   ```dotenv
   # base env
   COMPOSE_PROJECT_NAME=mobybolt

   # networking
   NETWORK_SUBNET=172.16.21.0/24
   NETWORK_GATEWAY=172.16.21.1
   NETWORK_IPRANGE=172.16.21.128/25
   ```

4. Create the base [docker compose file](https://docs.docker.com/compose/compose-file/compose-file-v3/):

   ```
   $ echo "include:" > docker-compose.yml
   ```

💡 The `docker compose` command will operate on the `docker-compose.yml` file located in the same directory where it is run. The `include` directive in the file `docker-compose.yml` will allow us to include the [YAML](https://yaml.org/) files of the Docker services that we will deploy later.

💡 The `docker compose` command will also automatically load all the environment variables contained in the `.env` file.