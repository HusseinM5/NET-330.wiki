# 9-2 Build a Network Challenge 2- BGP

## Basic BGP Configuration

First make sure a network is assigned to interfaces, and they are up. The following commands were used during the lab to configure BGP:

```
> router bgp <AS number>
> neighbor <ip address> remote-as <neighbor network AS number>
> network <network address> mask <netmask>
```

"Just like IP addresses, ASNs (Autonomous System Numbers) have to be unique on the Internet. The main reason for this is that BGP uses the AS number for its loop prevention mechanism" was taken from [here](https://networklessons.com/bgp/bgp-private-and-public-as-range)

Here is an example from the lab:

```
> router bgp 1010
> neighbor 192.168.2.2 remote-as 3033
> neighbor 192.168.1.2 remote-as 2054
> network 192.168.1.0 mask 255.255.255.252
```