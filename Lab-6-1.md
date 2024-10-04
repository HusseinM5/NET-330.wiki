# Lab 6-1 NAT Configuration - Static NAT


## Configure Router interfaces

First router:
```
# interface fastethernet 0/0
# ip address 10.0.0.1 255.0.0.0
# no shutdown
# interface serial 0/0/0
# ip address 20.0.0.2 255.0.0.0
# no shutdown
```
Second router:
```
# interface fastethernet 0/0
# ip address 30.0.0.1 255.0.0.0
#no shutdown
# interface serial 0/0/0
# ip address 20.0.0.1 255.0.0.0
# clock rate 64000
# bandwidth 64
# no shutdown
```

## Configure Routing

We can configure our routing using the following command on the first router:
```
# ip route 30.0.0.0 255.0.0.0 20.0.0.1
```
Run the following command on the second router:
```
# ip route 50.0.0.0 255.0.0.0 20.0.0.2

```

## Configure Static NAT

We need to define the Inside and Outside on our NAT interfaces and then create the static rule on the first router:

```
# interface fastEthernet 0/0
# ip nat inside
# interface serial 0/0/0
# ip nat outside
# ip nat inside source static 10.0.0.2 50.0.0.1
```