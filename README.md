# DMZ Network Segmentation with pfSense

A segmented virtual network built with pfSense and VirtualBox, with four isolated zones: **LAN, STAFF, GUEST and DMZ**.

## Overview
This lab simulates a small-business network where each zone has its own firewall rules. The goal is to limit access between zones so a compromise in one area (e.g. the DMZ web server) can't reach internal systems.

## Tools Used
- pfSense (firewall/router)
- VirtualBox
- Kali Linux (testing client)
- dmz-server VM (Apache web server)

## Network Zones
| Zone | Purpose |
|------|---------|
| LAN | Internal trusted network |
| STAFF | Staff devices |
| GUEST | Isolated guest access |
| DMZ | Public-facing web server |

## Interface Assignments


![Interface Assignments](Interface-Assignments.png)



## Firewall Rules
**DMZ rules**


![DMZ firewall rule](DMZ-Firewall-rule.png)



**STAFF rules**


![Staff rules](staff-rules.png)



**GUEST rules**


![Guest rules](guest-rules.png)



**All rules complete**


![Rules complete](rules-complete.png)



## Services


![DMZ service](dmz-service.png)




![Staff service](staff-service.png)




![Guest service](guest-service.png)



## DMZ Web Server
Apache running on the DMZ server:


![Apache running](dmz-apache-running.png)



## Testing and Results
**LAN can reach the DMZ web server**


![LAN to DMZ web](lan%20to%20dmz%20web.png)



**STAFF can reach the DMZ web server**


![Staff to DMZ web](staff%20to%20dmz%20web.png)



**DMZ cannot reach LAN (blocked)**


![DMZ to LAN blocked](dmz%20to%20lan%20blocked.png)



**STAFF and GUEST isolated from each other (blocked)**


![Staff guest blocked](staff-guest-blocked.png)



**Firewall log showing blocked traffic**


![Firewall log](firewall-log.png)



## Key Takeaways
- Segmenting the network contains the damage if one zone is compromised.
- The DMZ only accepts the traffic it needs and can't initiate connections to internal networks.
- Firewall logs confirm the rules are working as intended.

## Skills Demonstrated
Network segmentation, firewall rule design, DMZ architecture, pfSense administration, virtualization, security testing.
