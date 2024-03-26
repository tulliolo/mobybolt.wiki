In the following sections, we will start it up and prepare the operating system for your MobyBolt.

This guide builds on the readily available personal computer. Although, using orchestrators such as Docker Swarm or Kubernetes, the same principles can be applied in a multihost environment, this scenario is considered out-of-scope.

# Hardware requirements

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
