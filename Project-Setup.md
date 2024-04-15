Let's start creating the base directory structure and files.

1. Log in to your node as `admin` user via Secure Shell (SSH).

2. Create the base directory structure and access it:

   ```
   $ mkdir -p apps/mobybolt
   $ cd apps/mobybolt
   ```

3. Create the base env file and populate it as follows:

   ```
   $ nano .env
   ```

   ```dotenv
   # base env

   COMPOSE_PROJECT_NAME=mobybolt
   ```

4. Create the base [docker compose file](https://docs.docker.com/compose/compose-file/compose-file-v3/):

   ```
   $ echo "include:" > docker-compose.yml
   ```

ℹ️ The `docker compose` command will operate on the `docker-compose.yml` file located in the same directory where it is run. It will also automatically load all the environment variables contained in the `.env` file.