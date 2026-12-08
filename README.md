# Zero-Trust Segmentation Lab

## Scenario
A company needs to separate its users from its servers and network devices. Users can access the company web page but have no access to the network devices (R1 and SW1). A separate administration segment manages those devices and can reach the server.

## Design
One 2911 router and one 2960 switch (router-on-a-stick over an 802.1Q trunk).

| Device | VLAN | Switch port | IP address | Gateway |
|---|---|---|---|---|
| Users PC | 10 | Fa0/1 | 192.168.10.10/24 | 192.168.10.1 |
| Server | 20 | Fa0/2 | 192.168.20.10/24 | 192.168.20.1 |
| Management PC | 30 | Fa0/3 | 192.168.30.10/24 | 192.168.30.1 |
| SW1 management | 30 | n/a | 192.168.30.2/24 | 192.168.30.1 |
| R1 G0/0 | trunk | G0/1 | .1 in each VLAN | n/a |

## Security controls
- ACLs: Users may only reach the server over HTTP; the server may only send replies.
- SSH version 2, with remote logins limited to the Management subnet.
- Port security (one MAC address per access port) and unused ports shut down.

See [configs.md](configs.md) for each command explained.

## Limits
- `established` checks TCP flags and is not stateful firewall inspection.
- MAC addresses can be spoofed, and the port violation response was not tested.
- No centralized logging or monitoring.
- Management cannot ping the Users PC.

Lab passwords are intentionally set to the placeholder `<password>`; a real network would use strong, unique ones.

# Step by Step

## 1. Network topology

![Network topology](screenshots/01-topology.png)

## 2. Create VLANs, access ports and trunk (includes fixing missing-space typos)

![Create VLANs, access ports and trunk (includes fixing missing-space typos)](screenshots/02-switch-vlan-config.png)

## 3. Configure router-on-a-stick subinterfaces

![Configure router-on-a-stick subinterfaces](screenshots/03-router-subinterfaces.png)

## 4. Verify VLAN port assignments

![Verify VLAN port assignments](screenshots/04-verify-vlans.png)

## 5. Verify router interfaces are up

![Verify router interfaces are up](screenshots/05-verify-router-interfaces.png)

## 6. Users PC reaches the Server and Management gateways

![Users PC reaches the Server and Management gateways](screenshots/06-gateway-pings.png)

## 7. Troubleshooting: Management PC did not answer

![Troubleshooting: Management PC did not answer](screenshots/07-troubleshoot-management-ping.png)

## 8. Baseline before ACLs: both hosts reachable

![Baseline before ACLs: both hosts reachable](screenshots/08-baseline-pings.png)

## 9. Apply ACLs (includes correcting two typos)

![Apply ACLs (includes correcting two typos)](screenshots/09-acl-config.png)

## 10. Users can load the web page

![Users can load the web page](screenshots/10-test-users-web-allowed.png)

## 11. Users cannot ping Server or Management

![Users cannot ping Server or Management](screenshots/11-test-users-ping-blocked.png)

## 12. Server cannot ping Users

![Server cannot ping Users](screenshots/12-test-server-ping-blocked.png)

## 13. Management can ping the Server

![Management can ping the Server](screenshots/13-test-management-ping-allowed.png)

## 14. ACL match counts

![ACL match counts](screenshots/14-verify-acl-matches.png)

## 15. Set router credentials and generate RSA keys

![Set router credentials and generate RSA keys](screenshots/15-router-ssh-keys.png)

## 16. Require SSH and limit logins to Management

![Require SSH and limit logins to Management](screenshots/16-router-ssh-access.png)

## 17. Give the switch a management address

![Give the switch a management address](screenshots/17-switch-management-ip.png)

## 18. Enable port security and shut down unused ports

![Enable port security and shut down unused ports](screenshots/18-port-security.png)

## 19. Management logs in to R1 over SSH

![Management logs in to R1 over SSH](screenshots/19-test-ssh-router.png)

## 20. Management logs in to SW1 over SSH

![Management logs in to SW1 over SSH](screenshots/20-test-ssh-switch.png)

## 21. Users cannot SSH to R1 or SW1

![Users cannot SSH to R1 or SW1](screenshots/21-test-users-ssh-blocked.png)

## 22. SSH version 2 is enabled on SW1

![SSH version 2 is enabled on SW1](screenshots/22-verify-switch-ssh.png)

## 23. Port security has learned one address on each of the three access ports

![Port security has learned one address on each of the three access ports](screenshots/23-verify-port-security.png)
