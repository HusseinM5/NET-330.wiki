# Lab 6-2 NAT Configuration - PAT

![image](https://github.com/user-attachments/assets/3ae2ffe0-d64b-49f3-8aef-80d5a425bc95)


## Configure PAT

First, we will need to set the Inside and Outside on the interfaces. Then we have to create an address pool:

```
# ip nat pool <pool name> <public ip 1> <public ip 2> netmask <netmask>
```
Here is an example from this lab:
```
# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

After that we will create an access-list to defines which internal ip's can use the public ip pool that we just created:
```
# access-list 1 permit <inside network> <wildcard mask of the inside network>
```
Here is an example:
```
# access-list 1 permit 192.168.0.0 0.0.0.255
```

Using the following command we can assign the pool and access-list:

```
# ip nat inside source list 1 pool test overload
```

To verify if our PAT configuration is working we can view the used TCP ports to track the connections:
```
# show ip nat translations
```

## Simulation Mode 

Simulation Mode can be helpful to track how are packets being moved through the network. It can also be used to figure out where the issue is, we are able to filter for a specific protocol, which is the best part of it:

![image](https://github.com/user-attachments/assets/01069088-89f5-41d4-a999-ea07d4b13c4c)

We can view the packets and how it moves through the network like this:

![image](https://github.com/user-attachments/assets/aa5beb79-3fc5-472a-b800-0382336bace4)

![image](https://github.com/user-attachments/assets/cb0e6694-c339-4f4d-b242-c4c4f372d4bc)
