<p align="center">
  <img atl="Fulcrum Logo" src="https://raw.githubusercontent.com/cculianu/Fulcrum-art/master/F_bal_stylized_1_256.png" />
</p>

[Fulcrum](https://github.com/cculianu/Fulcrum) is a fast & nimble SPV server for Bitcoin created by Calin Culianu. It can be used as an alternative to Electrs because of its performance, as we can see in Craig Raw's [comparison](https://www.sparrowwallet.com/docs/server-performance.html) of servers.

# Requirements

- [Bitcoin Knots](bitcoin-knots) or [Bitcoin Core](bitcoin-core)
- ~ 130GB of free storage for the database

**:exclamation: Fulcrum is a replacement for [Electrs](electrs), these two services cannot be run at the same time (due to the same standard ports used). If you already have Electrs installed, please [uninstall](electrs#uninstall) it before proceeding.**