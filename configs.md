# Configuration Reference

Start each session with `enable` and `configure terminal`, finish with `end`, then save with `copy running-config startup-config`.

## SW1: VLANs and trunk

| Command | What it does |
|---|---|
| `hostname SW1` | Names the switch |
| `vlan 10 / name USERS` | Creates and labels the Users VLAN |
| `vlan 20 / name SERVERS` | Creates the Servers VLAN |
| `vlan 30 / name MANAGEMENT` | Creates the Management VLAN |
| `interface fa0/1 (fa0/2, fa0/3)` | Selects each access port |
| `switchport mode access` | Sets an end-device port |
| `switchport access vlan 10 (20, 30)` | Assigns the port to its VLAN |
| `interface g0/1` | Selects the router link |
| `switchport mode trunk` | Carries all VLANs over one link |

## R1: inter-VLAN routing

| Command | What it does |
|---|---|
| `hostname R1` | Names the router |
| `interface g0/0 / no shutdown` | Turns on the physical port |
| `interface g0/0.10 (.20, .30)` | Creates a subinterface per VLAN |
| `encapsulation dot1Q 10 (20, 30)` | Ties it to the VLAN tag |
| `ip address 192.168.10.1 255.255.255.0` | Sets the gateway (use .20.1 and .30.1 for the others) |

## R1: access control lists

| Command | What it does |
|---|---|
| `ip access-list extended USERS-IN` | Creates the Users rule list |
| `permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 80` | Allows Users to reach the web server |
| `deny ip any any` | Blocks everything else (end of both lists) |
| `ip access-list extended SERVERS-IN` | Creates the Servers rule list |
| `permit tcp host 192.168.20.10 eq 80 192.168.10.0 0.0.0.255 established` | Allows web replies to Users |
| `permit tcp host 192.168.20.10 192.168.30.0 0.0.0.255 established` | Allows TCP replies to Management |
| `permit icmp host 192.168.20.10 192.168.30.0 0.0.0.255 echo-reply` | Allows ping replies to Management |
| `interface g0/0.10 / ip access-group USERS-IN in` | Filters traffic arriving from Users |
| `interface g0/0.20 / ip access-group SERVERS-IN in` | Filters traffic arriving from the server |

## R1 and SW1: SSH

| Command | What it does |
|---|---|
| `ip domain-name lab.local` | Sets the domain used to name the SSH keys |
| `username admin secret <password>` | Creates the login account with a hashed password |
| `enable secret <password>` | Protects privileged mode |
| `crypto key generate rsa` | Creates the SSH keys (2048 bits) |
| `ip ssh version 2` | Allows only SSH version 2 |
| `access-list 10 permit 192.168.30.0 0.0.0.255` | Matches the Management subnet |
| `login local` | Uses the local account for remote logins |
| `transport input ssh` | Allows SSH only, no Telnet |
| `access-class 10 in` | Limits remote logins to list 10 |
| `line vty 0 4 (also 5 15 on SW1)` | Selects the remote login lines |

## SW1: management address

| Command | What it does |
|---|---|
| `interface vlan 30` | Creates the switch's management interface |
| `ip address 192.168.30.2 255.255.255.0` | Gives it an address |
| `no shutdown` | Turns it on |
| `ip default-gateway 192.168.30.1` | Lets the switch reply to other subnets |

## SW1: port security

| Command | What it does |
|---|---|
| `interface range fa0/1 - 3` | Selects the three access ports |
| `switchport port-security` | Turns port security on |
| `switchport port-security maximum 1` | Allows one MAC address |
| `switchport port-security mac-address sticky` | Learns and records that address |
| `switchport port-security violation shutdown` | Disables the port on a violation |
| `interface range fa0/4 - 24, g0/2` | Selects unused ports |
| `shutdown` | Turns them off |
