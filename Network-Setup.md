Let's create a network for our project.

ℹ️ Docker relies on networks for internal container communication. Containers that reside on the same network will be able to reach each other using either the internal IP address or the name of the service. Containers that need external visibility (from the host) will need to publish a port via the `docker-compose.yml` file (Docker will automatically handle NAT, firewall, and port forwarding).

Follow the next instructions to create a project network with the following values:

**Name** | **Subnet<br/>(NETWORK_SUBNET)** | **Gateway<br/>(NETWORK_GATEWAY)** | **Dynamic Range<br/>(NETWORK_IPRANGE)** | **Static Range** |
:---:|:---:|:---:|:---:|:---:
**mobybolt_default** | 172.16.21.0-255 | 172.16.21.1 | 172.16.21.128-254 | 172.16.21.2-127 |

💡 Each container will automatically receive an address from the configured **dynamic DHCP address range** (172.16.21.128-254). In addition, we keep a **static address range** (172.16.21.2-127). Static addressing (generally not necessary, since services can be invoked by name) will be used exclusively for the bitcoin service itself and for the containers that the bitcoin service needs to reach (tor, i2p). In fact, if you wanted to implement the (optional) configuration in Bitcoin Core to reject non-private networks, name resolution would be disabled and you could only reach other containers via the IP address (which will therefore have to be static).

# Operational Steps

1. Log in to your node as `admin` user via Secure Shell (SSH).

2. Access the project directory:

   ```
   $ cd apps/mobybolt
   ```

3. Open the `.env` file and append the following content to the end:

   ```
   $ nano .env
   ```

   ```dotenv
   NETWORK_SUBNET=172.16.21.0/24
   NETWORK_GATEWAY=172.16.21.1
   NETWORK_IPRANGE=172.16.21.128/25
   ```   

4. Open the `docker-compose.yml` file and append the following content to the end (after the `include` directive):

   ```
   $ nano docker-compose.yml
   ```

   ```yml
   networks:
    default:
      name: ${COMPOSE_PROJECT_NAME}_default
      external: true
   ```

   **⚠️ Be sure to follow the exact indentation above... YAML is very sensitive to this!**   

5. Create the `create_network.sh` script and populate it with the following content:

   ```
   $ nano create_network.sh
   ```

   ```bash
   #!/bin/bash
   set -euo pipefail

   source .env
   docker network create --subnet $NETWORK_SUBNET --gateway $NETWORK_GATEWAY --ip-range $NETWORK_IPRANGE "$COMPOSE_PROJECT_NAME"_default
   ```

6. Assign execute permissions to the `create_network.sh` file:

   ```
   $ chmod u+x create_network.sh
   ```

7. Run the `create_network.sh` script:

   ```
   $ ./create_network.sh
   ```

8. Verify the creation of the `mobybolt_default` network:

   ```
   $ docker network ls
   > $ docker network ls
   >> NETWORK ID     NAME               DRIVER    SCOPE
   >> 97d9bc0a5729   bridge             bridge    local
   >> d065b4101d11   host               host      local
   >> e9404d7e7b7b   mobybolt_default   bridge    local
   >> ff3563f2a97e   none               null      local
   ```