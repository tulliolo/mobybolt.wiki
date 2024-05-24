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
1. we define the `I2P_VERSION` as the latest available;
2. we define a static address for the container;