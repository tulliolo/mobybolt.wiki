<p align="center">
  <img atl="BTC RPC Explorer Logo" src="https://cdn.bitcoinexplorer.org/public/2024-04-22-adb80713ff/img/network-mainnet/logo.svg" width="15%" />
</p>

Run your own private blockchain explorer with [BTC RPC Explorer](https://github.com/janoside/btc-rpc-explorer). Trust your node, not some external services.

❗ To follow this section, log in to your node as `admin` user via Secure Shell (SSH) and access the project's home:

```
$ cd apps/mobybolt
```

# Requirements

- [Bitcoin Knots](bitcoin-knots) or [Bitcoin Core](bitcoin-core)
- [Fulcrum](fulcrum) or [Electrs](electrs)

# Introduction

After the MobyBolt runs your own fully validated node, and even acts as a backend for your hardware wallet with [Fulcrum](fulcrum), the last important puzzle piece to improve privacy and financial sovereignty is your own Blockchain Explorer. It lets you query transactions, addresses, and blocks of your choice. You no longer need to leak information by querying a third-party blockchain explorer that can be used to get your location and cluster addresses.

[BTC RPC Explorer](https://github.com/janoside/btc-rpc-explorer) provides a lightweight and easy to use web interface to accomplish just that. It's a database-free, self-hosted Bitcoin blockchain explorer, querying [Bitcoin Knots](bitcoin-knots) and [Fulcrum](fulcrum) via RPC.

# Prepare

Create the BTC RPC Explorer directory:

```
$ mkdir btcrpcexplorer
```

## Prepare the environment

Edit the `.env` file and append the following content to the end:

```
$ nano .env
```

```dotenv
# BTC RPC Explorer
BTCEXP_VERSION=3.4.0
BTCEXP_GID=1102
BTCEXP_UID=1102

```

:bulb: In this file:
1. we define the `BTCEXP_VERSION` (check the latest available version [here](https://github.com/janoside/btc-rpc-explorer/releases));
2. we define the `uid` (user id) and `gid` (group id) of the explorer user.

## Prepare the Dockerfile

Create the [Dockerfile](https://docs.docker.com/reference/dockerfile/) and populate it with the following content:

```
$ nano btcrpcexplorer/Dockerfile
```

```Dockerfile
# base image
FROM node:lts AS base

# install dependencies
RUN set -eux && \
    apt update && \
    apt install -y \
      curl \
      git && \
    rm -rf /var/lib/apt/lists/*


# builder image
FROM base AS builder

ARG BTCEXP_VERSION

ENV BTCEXP_GIT_URL="https://github.com/janoside/btc-rpc-explorer.git" \
    BTCEXP_SIG_URL="https://github.com/janoside.gpg"

# import signatures and clone repository
RUN set -eux && \
    curl "$BTCEXP_SIG_URL" | gpg --import && \
    git clone --branch "v$BTCEXP_VERSION" "$BTCEXP_GIT_URL"

WORKDIR /btc-rpc-explorer

RUN set -eux && \
    # check signatures
    git verify-commit "v$BTCEXP_VERSION" && \
    # install btcrpcexplorer
    npm install

    
# result image
FROM node:lts

# install dependencies
RUN set -eux && \
    apt update && \
    apt install -y curl && \
    rm -rf /var/lib/apt/lists/*

# default uid for btcrpcexplorer user
ARG BTCEXP_GID=1102
ARG BTCEXP_UID=1102

ARG BITCOIN_GID=1100

RUN set -xe && \
    # set node user and group guid
    groupmod -g $BTCEXP_GID node && \
    usermod -u $BTCEXP_UID node && \
    # create bitcoin group and add node user to bitcoin group
    addgroup --gid $BITCOIN_GID bitcoin && \
    adduser node bitcoin

# copy app
COPY --from=builder --chown=node:node /btc-rpc-explorer/ /home/node/

# switch user
USER node
WORKDIR /home/node
ENTRYPOINT ["npm", "start"]

```

:bulb: In this file:
1. we define a builder image (`builder`, based on the official [node](https://hub.docker.com/_/node/) image) to buid BTC RPC Explorer from github sources, verifying version tag signatures;
2. we define a result image:
   1. installing some needed dependencies;
   2. copying binaries from builder image;
   3. configuring the `node` user and the directories to which he will have access;
   4. adding the `node` user to the `bitcoin` group for RPC cookie authentication.