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
