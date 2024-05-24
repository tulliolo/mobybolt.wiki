<p align="center">
  <img src="https://bitcoinknots.org/knots-long.png" alt="Bitcoin Knots logo" />
</p>

We install [Bitcoin Knots](https://bitcoinknots.org/), an alternative client implementation of the Bitcoin network. If you prefer to use [Bitcoin Core](bitcoin-core), please refer to the bonus guide.

:information_source: In Bitcoin Knots >25.1 all spam filters are up to date

**❗ You can't install Bitcoin and Knots and Bitcoin Core together.** 

**❗ To follow this section, log in to your node as `admin` user via Secure Shell (SSH) and access the project's home:**

```
$ cd apps/mobybolt
```

# This may take some time

Bitcoin Core will download the full Bitcoin blockchain, and validate all transactions since 2009. We're talking more than 800000 blocks with a size of over 465 GB, so this is not an easy task.

# Prepare

Create the tor directory:

```
$ mkdir bitcoin
```

## Prepare the environment

Edit the `.env` file and append the following content to the end:

```
$ nano .env
```

```dotenv
# bitcoin
BITCOIN_VERSION=26.1.knots20240513
BITCOIN_ADDRESS=172.16.21.4
BITCOIN_GID=1100
BITCOIN_UID=1100

```

:bulb: In this file:
1. we define the `BITCOIN_VERSION` (check the latest available version [here](https://github.com/bitcoinknots/bitcoin/releases));
2. we define a static address for the container;
3. we define the `uid` (user id) and `gid` (group id) of the bitcoin user.

## Prepare the Dockerfile

Create the [Dockerfile](https://docs.docker.com/reference/dockerfile/) and populate it with the following content:

```
$ nano bitcoin/Dockerfile
```

```Dockerfile
# base image
FROM debian:stable-slim as base

# install dependencies
RUN set -eux && \
    apt update && \
    apt install -y \
        # build requirements
        automake \
        autotools-dev \
        bsdmainutils \
        build-essential \
        ccache \
        curl \
        git \
        imagemagick \
        librsvg2-bin \
        libtool \
        pkg-config \
        python3 \
        # dependencies
        libboost-dev \
        libevent-dev \
        libsqlite3-dev \
        libzmq3-dev && \    
    rm -rf /var/lib/apt/lists/*


# builder image
FROM base as builder

ARG BITCOIN_VERSION

ENV BITCOIN_URL="https://github.com/bitcoinknots/bitcoin.git" \
    BITCOIN_KEYS_URL="https://api.github.com/repositories/355107265/contents/builder-keys"

RUN set -eux && \
    # clone repository
    git clone --branch "v$BITCOIN_VERSION" $BITCOIN_URL  && \
    # imports automatically all signatures from the Bitcoin Core release attestations (Guix) repository
    curl -s \
        $BITCOIN_KEYS_URL |\
        grep download_url |\
        grep -oE "https://[a-zA-Z0-9./-]+" |\
        while read url; do \
            curl -s "$url" |\
            gpg --import; \
        done

# copy patches
COPY patches/ /patches/

WORKDIR bitcoin

RUN set -xe && \
    # verify signature
    git verify-tag "v$BITCOIN_VERSION" && \
    # build bdb 4.8 (for legacy wallet)
    make -C depends NO_BOOST=1 NO_LIBEVENT=1 NO_QT=1 NO_SQLITE=1 NO_NATPMP=1 NO_UPNP=1 NO_ZMQ=1 NO_USDT=1 && \
    # apply patches (if any)
    for patch in $( find /patches -type f ); do \
        git apply $patch; \
    done && \
    # configure
    ./autogen.sh && \
    export BDB_PREFIX="$PWD/depends/$( ls depends | grep linux-gnu )" && \
    ./configure \
        BDB_LIBS="-L${BDB_PREFIX}/lib -ldb_cxx-4.8" BDB_CFLAGS="-I${BDB_PREFIX}/include" \
        --disable-bench \
        --disable-gui-tests \
        --disable-maintainer-mode \
        --disable-man \
        --disable-tests \
        --with-daemon=yes \
        --with-gui=no \
        --with-qrencode=no \
        --with-utils=yes && \
    # build
    make -j$(nproc) && \
    # install
    make install


# result image
FROM debian:stable-slim

# copy bitcoin binaries and libraries
COPY --from=builder /usr/local/bin/ /usr/local/bin/
COPY --from=builder /usr/local/lib/ /usr/local/lib/

# install dependencies
RUN set -eux && \
    apt update && \
    apt install -y \
        libevent-dev \
        libsqlite3-dev \
        libzmq3-dev && \
    rm -rf /var/lib/apt/lists/*

# default uid for bitcoin user
ARG BITCOIN_GID=1100
ARG BITCOIN_UID=1100

# default gid for tor group
ARG TOR_GID=102

RUN set -eux && \
    # setup bitcoin user
    addgroup --gid $BITCOIN_GID bitcoin && \
    adduser --disabled-password --comment "" --gid $BITCOIN_GID --uid $BITCOIN_UID bitcoin && \
    addgroup --gid $TOR_GID tor && \
    adduser bitcoin tor && \
    # setup dirs and permissions
    mkdir -m 0750 /home/bitcoin/.bitcoin && \
    mkdir -m 0700 /run/bitcoind && \
    chown bitcoin:bitcoin /home/bitcoin/.bitcoin /run/bitcoind

# setup entrypoint
COPY --chmod=0755 ./docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]

# switch user
USER bitcoin

```

:bulb: In this file:
1. we define a builder image (`builder`) to buid bitcoin from github sources, verifying version tag signatures;
2. we define a result image:
   1. installing the needed dependencies;
   2. copying libraries and binaries from the builder image;
   3. configuring the `bitcoin` user and the directories to which he will have access;
   4. setting the `entrypoint` (the script to run when the container starts).

## Create the entrypoint

Create the [entrypoint](https://docs.docker.com/reference/dockerfile/#entrypoint) file and populate it with the following content:

```
$ nano bitcoin/docker-entrypoint.sh
```

```Shell
#!/bin/bash
set -eo pipefail

function die_func() {
  echo "INFO: got SIGTERM... exiting"
  exit 1
}
trap die_func TERM

function wait_for_config () {
  echo "WARNING: missing configuration file"
  while ! [[ -f $CONF_FILE ]]; do
    echo "--> waiting for $CONF_FILE"
    sleep 30
  done
  echo "INFO: found configuration file!"
}

CMD=$@

DATA_DIR=/home/bitcoin/.bitcoin
CONF_FILE="$DATA_DIR/bitcoin.conf"
PID_FILE=/run/bitcoind/bitcoind.pid

if [[ $# -eq 0 ]]; then
  # missing parameters, run bitcoind
  CMD="bitcoind -conf=$CONF_FILE -datadir=$DATA_DIR -pid=$PID_FILE"
  if ! [[ -f $CONF_FILE ]]; then
    wait_for_config
  fi
fi

exec $CMD

```

:bulb: In this file:
1. we define the default files and directories;
2. we wait for a configuration file;
3. we run bitcoin.

## Configure Bitcoin

Create the bitcoin configuration file and populate it with the following content:

```
$ nano bitcoin/bitcoin.conf
```

```INI
# MobyBolt: bitcoind configuration
# /home/bitcoin/.bitcoin/bitcoin.conf

## Bitcoin daemon
server=1
txindex=1

# Additional logs
debug=tor
debug=i2p

# Assign read permission to the Bitcoin group users
startupnotify=chmod g+r /home/bitcoin/.bitcoin/.cookie

# Disable debug.log
nodebuglogfile=1

# Avoid assuming that a block and its ancestors are valid,
# and potentially skipping their script verification.
# We will set it to 0, to verify all.
assumevalid=0

# Enable all compact filters
blockfilterindex=1
# Support filtering of blocks and transactions with bloom filters
peerbloomfilters=1
# Serve compact block filters to peers per BIP 157
peerblockfilters=1
# Maintain coinstats index used by the gettxoutsetinfo RPC
coinstatsindex=1

# Network
bind=172.16.21.4:8333
bind=172.16.21.4:8334=onion
listen=1

# Connect to clearnet using Tor SOCKS5 proxy
proxy=172.16.21.2:9050
onion=172.16.21.2:9050

# Tor control <ip:port> to use if onion listening enabled.
torcontrol=172.16.21.2:9051

# I2P SAM proxy to reach I2P peers and accept I2P connections
i2psam=172.16.21.3:7656

# RPC
rpcbind=0.0.0.0
rpcallowip=172.16.21.0/24

# ZMQ
zmqpubhashblock=tcp://0.0.0.0:8433

# Initial block download optimizations (set dbcache size in megabytes 
# (4 to 16384, default: 300) according to the available RAM of your device,
# recommended: dbcache=1/2 x RAM available e.g: 4GB RAM -> dbcache=2048)
# Remember to comment after IBD!
dbcache=4096
blocksonly=1

```

**:warning: `dbcache=...` need to be adjusted to your hardware capacity**