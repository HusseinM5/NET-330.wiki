# Lab 8-1B OSPF PT Activity

To configure OSPF, we need first to configure the interfaces, and make sure they are not off. Here is the commands that were used to configure OSPF:

```
> router ospf <process ID>
> router ospf 1
```

To set an area for an interface:
```
> network <network_address> <wildcard_mask> area <number>
```

Here is an example:
```
> network 10.14.1.0 0.0.0.7 area 0
```