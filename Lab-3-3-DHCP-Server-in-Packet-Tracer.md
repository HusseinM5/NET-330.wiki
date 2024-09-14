**Note: During this lab we are using the same subnets that we created from the previous one (Lab 2-1).**

## Configure DHCP Server

Open the DHCP Server and then select `DHCP` in the `Services` tab. The first thing we need to do is to enable DHCP. Then we can create a new pool for each VLAN we have. Here is my configuration:

![image](https://github.com/user-attachments/assets/033fd498-f8c9-4cb0-9ef3-915bd69f7285)

**Note: serverPool is the default pool and can not be removed, so we are using it for the management VLAN**

## Assigning IP through DHCP

Before we switch all the systems to use DHCP we still need to configure `East-Core-Switch`. We will have to go into each VLAN interface and make sure we set the correct DHCP server IP Address, so the systems/computers know to who it will communicate to. This could be done using the following commands:

```
> interface vlan <VLAN Number>
> ip helper-address <DHCP server IP Address>
```

After that we can switch all the systems to DHCP and it will get an IP Addresses assigned through our DHCP server:
![image](https://github.com/user-attachments/assets/20363c72-73c0-4b1e-9dfd-921f0a997063)
