Hello

Each Router had a specific AS number above them

to configure the BGP routing for each router you type it like so:

```
router bgp 3033
neighbor 192.168.x.x remote-as 2054
```

something along those lines (neighbor *ip_of_peer* remote-as *AS-number_of_peer*)

After that, you would have to advertise other networks within that AS, like:

```
network 192.168.x.x mask 255.255.255.252
```

something like that