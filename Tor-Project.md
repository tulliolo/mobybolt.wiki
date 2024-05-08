We use Tor, a free software built by the [Tor Project](https://www.torproject.org/). It allows you to anonymize internet traffic by routing it through a network of nodes, hiding your location and usage profile.

It is called "Tor" for "The Onion Router": information is routed through many hops and encrypted multiple times. Each node decrypts only the layer of information addressed to it, learning only the previous and the next hop of the whole route. The data package is peeled like an onion until it reaches the final destination.

The tor network also hosts hidden services, which can be reached via an "onion" address.

**❗ To follow this section, log in to your node as `admin` user via Secure Shell (SSH) and access the project's home:**

```
$ cd apps/mobybolt
```

# Prepare

Create the tor directory:

```
$ mkdir tor
```

## Prepare the environment

Edit the `.env` file and appent the following content to the end:

```
$ nano .env
```

```dotenv
# tor
TOR_VERSION=0.4.8.11
TOR_GID=102
TOR_UID=102
```

:bulb: In this file:
1. we define the `TOR_VERSION` (check the latest version available at ...)
2. we define the `uid` (user id) and `gid` (group id) of the tor user