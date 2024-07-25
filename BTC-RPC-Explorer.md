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