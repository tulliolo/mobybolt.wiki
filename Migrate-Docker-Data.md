You can take advantage of this guide in the following situations:

- you have already installed MobyBolt on a single disk and want to migrate to the configuration with a separate storage for Docker data;
- you want to replace the disk for Docker data that is already on your system.


***

If you want to use a different disk to store Docker data (with blockchain and other databases) independently of the disk of the system, you can follow these instructions.

:warning: This configuration is optional, but **highly recommended**: in this way, in case of migration to another PC, it will be enough to reinstall the operating system and Docker, reconnect the secondary disk, and all Docker applications will restart in the same state as before.

# Identify the secondary disk

Run the following command (with **example** output):

>```
>$ lsblk -o NAME,MOUNTPOINT,UUID,FSTYPE,SIZE,LABEL,MODEL
>> NAME   MOUNTPOINT UUID                                 FSTYPE  SIZE LABEL MODEL
>> sda                                                             20G       CYX-SSD-S1000
>> ├─sda1 /boot/efi  ED3D-37B3                            vfat    512M       
>> ├─sda2 /          b6649e30-d00b-4fd8-8ce0-b85be4c3075b ext4   18.5G       
>> └─sda3 [SWAP]     b39d91f1-065d-41fd-be35-cbd96ac1ff3a swap    976M       
>> sdb                                                            1.9T       SPCC Solid State Disk
>```

Here we will see if the new disk has been detected by the system and what unit name has been assigned to it. Normally `sda` is the name assigned for the primary disk and `sdb` for the secondary disk, but your case could be different, pay attention to the `SIZE` and `MODEL` columns to identify each one, e.g: `1.9T`, `SPCC Solid State Disk`.

# Check drive performance

A performant SATA/USB3 unit storage is essential for your node.

Let's check if your drive works well as-is:

>```
>$ sudo hdparm -t --direct /dev/sdb
>> Timing O_DIRECT disk reads: 932 MB in  3.00 seconds = 310.23 MB/sec
>```

**:warning: Remember to replace `sdb` with your device, detected during the previous step.**

ℹ️ If the measured speed is more than 150MB/sec, you're good.

# Create a new partition

**:warning: This will erase any data that may be on the disk!**

Type this command to use the `fdisk` utility and manage the secondary disk:

>```
>$ sudo fdisk /dev/sdb
>```

**:warning: Remember to replace `sdb` with your device, detected during the previous step.**

You will be in the fdisk prompt, where you'll need to follow the next steps:

1. Type `g` and `enter/return` key in order to create a new GPT Partition Table.

2. Type `n` in order to create a new primary partition, and then press `enter/return` key until the prompt shows you: `Created a new partition X of type 'Linux filesystem'`.

3. Type `w` and `enter/return` key in order to save the configuration and exit.

⚠️ If you have pre-existing partitions, you may encounter a message like: `Partition X contains a Y signature. Do you want to remove the signature? [Y]es/[N]o`. In this case, type `y` and press `enter/return` key until the prompt shows you: `The signature will be removed by a write command`.

ℹ️ This will create a new partition called probably `sdb1`.

AGGIUNGERE IMMAGINI

Finally, format the new partition to `Ext4` and obtain the `UUID`:

>```
>$ sudo mkfs.ext4 /dev/sdb1
>```

**:warning: Remember to replace `sdb1` with your partition, created during the previous step.**

The output will look similar to the following as an example: