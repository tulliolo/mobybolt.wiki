In the following sections, we will start it up and prepare the operating system for your MobyBolt.

# Preparations

This guide builds on the readily available personal computer. Although, using orchestrators such as Docker Swarm or Kubernetes, the same principles can be applied in a multihost environment, this scenario is considered out-of-scope.

## Hardware requirements

You need the following hardware:
- Personal Computer with x86_64 CPU and 8+ GB RAM
- Internal storage: 2+ TB, an SSD is recommended
- Pen drive: 4+ GB
- Temporary monitor screen or television
- Temporary keyboard USB/PS2

You might also want to get this optional hardware:
- UPS (uninterruptible power supply)

## Write down your passwords

You will need several passwords, and it's easiest to write them all down in the beginning, instead of bumping into them throughout the guide. They should be unique and very secure, at least 12 characters in length. **Do not use uncommon special characters**, spaces, or quotes (‘ or “).

- [ A ] Master user password
- [ B ] Bitcoin RPC password
- [ C ] LND wallet password
- [ D ] BTC-RPC-Explorer password (optional)
- [ E ] ThunderHub password

# Operating System

We configure the PC and install the latest Debian operating system.

- Direct download Debian by going to the official [website](https://www.debian.org/) and clicking on the **[Download]** button
- Flash the downloaded operating system **debian-x.y.z-amd64-netinst.iso** to the pen drive, using tools like [Balena Etcher](https://www.balena.io/etcher/), [command line](https://linuxconfig.org/how-to-make-a-bootable-usb-from-an-iso-in-linux) or whatever...