# Lab 6-1

Setting the NAT wasn't too bad to figure out. Basically, it's making the router understand which port goes to the *inside* and which goes to the *outside*

In this lab, we did that for both Routers 0 and 1, as they both had their own internal networks

```
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```

- These commands were used for the router connected to the server

```
Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit
```

- These commands were used for the router connected to the pcs

```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

- This was for configuring the routing. You would type this on both (the one above is meant for router 1, basically telling it to find 30.0.0.0 (network for pcs) using 20.0.0.1 (the router port) 

```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```

- This was for determining the inside and outside NAT interfaces, inside being the internal network and outside being whatever is connected to the serial port of the router


<br>

# Lab 6-2

This lab was basically telling us to do the commands we learned before on our own (sorta)

We also learned a bit about address pools and access lists; Address Pools hold a number of IP addresses that the internal network clients can use (only 1 in this case), and the access list has the list of clients that are allowed to use the pool

```
Router>enable
Router#configure terminal
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 192.168.0.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 30.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```

- Router 1 Configuration ^^

```
Router>enable
Router#configure terminal
R2(config)#interface fastethernet 0/0
R2(config-if)#ip address 20.0.0.1 255.0.0.0
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#interface serial 0/0/0
R2(config-if)#ip address 30.0.0.2 255.0.0.0
R2(config-if)#no shutdown
R2(config-if)#exit
```

- Router 2 Configuration ^^

****

And then on Router 1 we have to set the default route to router to

```
R1(config)#ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

