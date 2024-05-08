We use Tor, a free software built by the [Tor Project](https://www.torproject.org/). It allows you to anonymize internet traffic by routing it through a network of nodes, hiding your location and usage profile.

It is called "Tor" for "The Onion Router": information is routed through many hops and encrypted multiple times. Each node decrypts only the layer of information addressed to it, learning only the previous and the next hop of the whole route. The data package is peeled like an onion until it reaches the final destination.

The tor network also hosts hidden services, which can be reached via an "onion" address.

**❗ To follow this section, log in to your node as `admin` user via Secure Shell (SSH) and access the project's home:**

```
$ cd apps/mobybolt
```

# Prepare
