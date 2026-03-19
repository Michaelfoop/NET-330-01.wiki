# Configuring OSPF

## To configure OSPF on each router, I would have to type in 2 commands

This command creates an OSPF instance

```
router ospf 1
```

<br>

This command tells said OSPF instance to advertise all of its directly connected networks on Area 0 (you would have to type the command for every network found on any ort in each router)

```
network 10.x.1.0 0.0.0.7 area 0
network 10.x.1.20 0.0.0.3 area 0
```

*the 0.0.0.7 part is the final usable IP address in that range*
