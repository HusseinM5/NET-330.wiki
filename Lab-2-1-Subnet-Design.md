## IP Table
![image](https://github.com/user-attachments/assets/805df99b-afb9-4afb-ab60-40d591c56b80)

## Basic Commands


**Elevate terminal**
```
> enable
```
**To enter the configuration terminal**
```
> configure terminal
```
**To exit any type of configuration**
```
> exit
```

## Configuring VLANs and Interfaces Port

Note: you need to be in configuration terminal.

**Create a VLAN**
```
> vlan 100
```
**Set a name for the VLAN**
```
> name <VLAN name>
```
**To configure a vlan on an interface range:**
```
> interface range FastEthernet 0/4-12
> switchport access vlan 100
```
**Change mode to trunc**
```
> switchport trunk encapsulation dot1q
> switchport mode trunk

> switchport trunk allowed vlan add <VLAN number>
```

## Enable Routing

We are able to enable routing and set the default gateway for each vlan using the following commands:

```
> ip routing
> interface vlan <vlan number>
> ip address <IP Address> <Subnetmask>
```