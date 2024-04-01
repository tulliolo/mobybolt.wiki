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

# Docker

It's finally time to install and configure [Docker](https://docs.docker.com/get-started/overview/).

## Overview

Docker provides the ability to package and run an application in a loosely isolated environment called a **container**. The isolation and security lets you run many containers simultaneously on a given host. Containers are lightweight and contain everything needed to run the application, so you don't need to rely on what's installed on the host. You can share containers while you work, and be sure that everyone you share with gets the same container that works in the same way.

Here is an overview of the main objects managed by Docker:
- **Images**<br/>An image is a read-only template with instructions for creating a Docker container. You can think of it as the "ISO" for installing an application.
- **Containers**<br/>A container is a runnable instance of an image. You can create, start, stop, move, or delete a container using the Docker API or CLI. Containers are _immutable_: when you remove a container, any changes you've made will be lost.