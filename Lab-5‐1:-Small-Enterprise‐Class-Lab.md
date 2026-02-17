# DHCP

the DHCP was pretty annoying to set up because I completely forgot how to set it up
<br>
- the default gateway and ip helper-address are not the same address. the helper-address is the address of the dhcp server (DG was x.x.0.1, DHCP server was x.x.0.2)

****

|Useful commands||
|-|-|
|show run [pipe] include helper| shows all the vlans' helper-address (for dhcp)|
|show ip interface brief [pipe] exclude down| shows all the ip addresses assigned to each vlan|
|no ip helper-address x.x.x.x|deletes an ip helper-address from a specific vlan (if accidently set a different dhcp address)|