Let's get all the necessary hardware parts and prepare some passwords.

>## Table of contents
>- [Hardware requirements](#hardware-requirements)
>- [Write down your passwords](#write-down-your-passwords)
>- [Secure your home network and devices](#secure-your-home-network-and-devices)

# Hardware requirements

This guide builds on the readily available personal computer. Although using orchestrators such as [Docker Swarm](https://docs.docker.com/engine/swarm/) or [Kubernetes](https://kubernetes.io/it/) the same principles can be applied in a multihost environment, this scenario is considered out-of-scope.

You need the following hardware:
- **Personal Computer** with x86_64 CPU and 8+ GB RAM
- **Internal storage**: 2+ TB, an SSD is recommended
- **Pen drive**: 4+ GB
- **Temporary monitor** screen or television
- **Temporary keyboard** USB/PS2

You might also want to get this optional hardware:
- **Internal storage for OS**: 64+ GB, an SSD is recommended<br/>
  > :warning: a disk dedicated to the operating system is recommended 
- **UPS** (uninterruptible power supply)<br/>
  > :warning: if you intend to implement the lightning node, please consider getting it

# Write down your passwords

You will need several passwords, and it's easiest to write them all down in the beginning, instead of bumping into them throughout the guide. They should be unique and very secure, at least 12 characters in length. **Do not use uncommon special characters**, spaces, or quotes (‘ or “).

- [ A ] Master user password
- [ B ] Bitcoin RPC password
- [ C ] LND wallet password
- [ D ] BTC-RPC-Explorer password (optional)
- [ E ] ThunderHub password

<p align="center">
  <img src="https://github.com/tulliolo/mobybolt/assets/23398432/4995b337-3afa-442e-94ac-f4ee093b4bd1" />
</p>

If you need inspiration for creating your passwords: the [xkcd: Password Strength](https://xkcd.com/936/) comic is funny and contains a lot of truth. Store a copy of your passwords somewhere safe (preferably in an open-source password manager like [KeePassXC](https://keepassxc.org/)), or whatever password manager you're already using, and keep your original notes out of sight once your system is up and running.

# Secure your home network and devices

While the guide will show you how to secure your node, you will interact with it from your computer and mobile phone and use your home internet network. Before building your MobyBolt, it is recommended to secure your home network and devices. Follow Parts 1 and 2 of this ["How to Secure Your Home Network Against Threats"](https://restoreprivacy.com/secure-home-network/) tutorial by Heinrich Long, and try to implement as many points as possible (some might not apply to your router/device).