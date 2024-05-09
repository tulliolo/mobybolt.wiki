You can follow this guide to uninstall some services of the MobyBolt suite, or the whole suite.

**❗ To follow this section, log in to your node as `admin` user via Secure Shell (SSH) and access the project's home:**

```
$ cd apps/mobybolt
```

# Uninstall a service

Follow this section to uninstall a single MobyBolt service (like Tor, Fulcrum, BTC RPC Explorer ecc...).

**:warning: Many of the services in this guide are interconnected. Before you uninstall an app, make sure it's not in the dependencies of other apps that are still active (you'll find the list of dependencies, if any, in each app's page) :warning:**