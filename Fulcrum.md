<p align="center">
  <img atl="Fulcrum Logo" src="https://raw.githubusercontent.com/cculianu/Fulcrum-art/master/F_bal_stylized_1_256.png" />
</p>

[Fulcrum](https://github.com/cculianu/Fulcrum) is a fast & nimble SPV server for Bitcoin created by Calin Culianu. It can be used as an alternative to Electrs because of its performance, as we can see in Craig Raw's [comparison](https://www.sparrowwallet.com/docs/server-performance.html) of servers.

❗ To follow this section, log in to your node as `admin` user via Secure Shell (SSH) and access the project's home:

```
$ cd apps/mobybolt
```

# Requirements

- [Bitcoin Knots](bitcoin-knots) or [Bitcoin Core](bitcoin-core)
- ~ 130GB of free storage for the database

:exclamation: Fulcrum is a replacement for [Electrs](electrs), these two services cannot be run at the same time (due to the same standard ports used). If you already have Electrs installed, please [uninstall](electrs#uninstall) it before proceeding.

# Introduction
**Bitcoin with hardware wallets**

The best way to safely keep your bitcoin (meaning the best combination of security and usability) is to use a hardware wallet (like [BitBox](https://shiftcrypto.ch/bitbox02), [Coldcard](https://coldcard.com/), [Ledger](https://www.ledger.com/), or [Trezor](https://trezor.io/)) in combination with your own Bitcoin node. This gives you security, privacy and eliminates the need to trust a third party to verify transactions.

Bitcoin Knots/Core on the MobyBolt itself is not meant to hold funds.

One possibility to use Bitcoin Core with your Bitcoin wallets is to use an Electrum server as middleware. It imports data from Bitcoin Knots/Core and provides it to software wallets supporting the Electrum protocol. Desktop wallets like [Sparrow](https://sparrowwallet.com/), the [BitBoxApp](https://shiftcrypto.ch/app/), [Electrum](https://electrum.org/), or [Specter Desktop](https://specter.solutions/desktop/) that support hardware wallets can then be used with your own sovereign Bitcoin node.

# Prepare

Create the fulcrum directory:

```
$ mkdir fulcrum
```

## Prepare the environment

Edit the `.env` file and append the following content to the end:

```
$ nano .env
```

```dotenv
# fulcrum
FULCRUM_VERSION=1.11.0
FULCRUM_GID=1101
FULCRUM_UID=1101

```

:bulb: In this file:
1. we define the `FULCRUM_VERSION` (check the latest available version [here](https://github.com/cculianu/Fulcrum/releases));
2. we define the `uid` (user id) and `gid` (group id) of the fulcrum user.
