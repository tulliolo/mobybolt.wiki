It's finally time to install and configure [Docker](https://docs.docker.com/get-started/overview/).

# Overview

Docker provides the ability to package and run an application in a loosely isolated environment called a **container**. The isolation and security lets you run many containers simultaneously on a given host. Containers are lightweight and contain everything needed to run the application, so you don't need to rely on what's installed on the host. You can share containers while you work, and be sure that everyone you share with gets the same container that works in the same way.

Here is an overview of the main objects managed by Docker:
- **Images**<br/>An image is a read-only template with instructions for creating a Docker container. You can think of it as the "ISO" for installing an application.
- **Containers**<br/>A container is a runnable instance of an image. You can create, start, stop, move, or delete a container using the Docker API or CLI. Containers are _immutable_: when you remove a container, any changes you've made will be lost.

# Firewall

You don't need to set up a firewall for applications running under Docker, as [Docker will directly manipulate iptables](https://docs.docker.com/network/packet-filtering-firewalls/) rules to provide network isolation.

However, it can be useful to integrate these rules to also manage the services that we have installed at the host level: `ssh` and `avahi`.

With the next configurations, we'll put in rules to close all host-level ports except those used by ssh, avahi, and Docker applications. These configurations will work in any case, with or without Docker running.

>:warning: Do not install firewall frontends such as `firewalld` or `ufw`, as they will be unusable with Docker. 