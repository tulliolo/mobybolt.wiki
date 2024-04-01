You are now on the command line of your own Bitcoin node. Let's start with the configuration.

From now on, all operations will be performed by [connecting in ssh](remote-access#access-with-secure-shell) as `admin` user.

# Disable root access

We will disable root access for security reasons.

## Disable Secure Shell root access

- Type the following command:
  >```ShellSession
  >$ sudo sed -i 's/^#PermitRootLogin .*$/PermitRootLogin no/' /etc/ssh/sshd_config
  >> [sudo] password for admin:
  >```
- Verify the configuration (the output should look like below):
  >```ShellSession
  >$ cat /etc/ssh/sshd_config | grep PermitRootLogin
  >> PermitRootLogin no
  >> # the setting of "PermitRootLogin prohibit-password".
  >```
- Restart the sshd service
  >```ShellSession
  >$ sudo systemctl restart sshd
  >```

## Disable root password

- Type the following command:
  >```ShellSession
  >$ sudo passwd -l root
  >> passwd: password changed.
  >```
- Try to become root using the root password defined during [installation](operating-system#install-debian) (you shouldn't be able to do this):
  >```ShellSession
  >$ su -
  >> Password: 
  >> su: Authentication failure
  >```

  >:bulb: From now on you will still have emergency root access using **`sudo`** and **`Password [ A ]`**:
  >
  >```ShellSession
  >$ sudo su -
  >> [sudo] password for admin:
  >$ exit
  >```

# Login with SSH keys (optional)

You can start to access MobyBolt without a password by following the [SSH keys bonus guide](login-with-ssh-keys)

# System update

It is important to keep the system up-to-date with security patches and application updates. The "Advanced Packaging Tool" (apt) makes this easy. To update the operating system and all installed software packages, run the following commands:

>```ShellSession
>$ sudo apt update
>$ sudo apt full-upgrade
>```

>:bulb: Do this regularly every few months to get security-related updates.

# Firewall

You don't need to set up a firewall for applications running under Docker, as [Docker will directly manipulate iptables](https://docs.docker.com/network/packet-filtering-firewalls/) rules to provide network isolation.

However, it can be useful to integrate these rules to also manage the services that we have installed at the host level: `ssh` and `avahi`.

With the next configurations, we'll put in rules to close all host-level ports except those used by ssh, avahi, and Docker applications. These configurations will work in any case, with or without Docker running.