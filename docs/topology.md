# Topology and addressing

Fictional company: **Acme Corp**. All "internet" addresses come from the documentation range 198.51.100.0/24 (RFC 5737), so no real public IP appears in this repo.

## Diagram

```mermaid
flowchart TB
    NET["Internet host<br/>198.51.100.100"] --- ISP["ISP1 router (IOSv)<br/>198.51.100.1"]
    ISP ---|"untrust 198.51.100.0/26"| FW1["PA-FW1 (active)"]
    ISP ---|"untrust 198.51.100.0/26"| FW2["PA-FW2 (passive)"]
    FW1 <-->|"HA1 e1/4 + HA2 e1/5"| FW2
    FW1 ---|"e1/2 trunk"| SW["Core switch (vIOS-L2)"]
    FW2 ---|"e1/2 trunk"| SW
    SW --- USERS["Users VLAN 10<br/>10.10.10.0/24"]
    SW --- SRV["Servers VLAN 20<br/>10.10.20.0/24 (AD/DNS)"]
    FW1 ---|"e1/3"| DMZ["DMZ 172.16.10.0/24<br/>web server"]
    FW2 ---|"e1/3"| DMZ
```

## Interface assignment (PAN-OS default names)

Both firewalls use the same data-plane interfaces. In active/passive HA the interface IPs belong to the active unit and move with it on failover.

| Firewall interface | Zone | IP address | VLAN | Connects to |
|---|---|---|---|---|
| ethernet1/1 | untrust | 198.51.100.2/26 | - | ISP1 Gi0/0 (PNETLab bridge network `untrust`) |
| ethernet1/2 | - (trunk parent) | none | trunk | Core switch |
| ethernet1/2.10 | trust-users | 10.10.10.1/24 | 10 | Users |
| ethernet1/2.20 | trust-servers | 10.10.20.1/24 | 20 | Servers (AD/DNS) |
| ethernet1/3 | dmz | 172.16.10.1/24 | - | DMZ (PNETLab bridge network `dmz`) |
| ethernet1/4 | - (type HA) | see HA table | - | HA1 to peer |
| ethernet1/5 | - (type HA) | see HA table | - | HA2 to peer |
| management | - | FW1 192.168.100.11/24, FW2 192.168.100.12/24 | - | PNETLab cloud (lab management) |

Published address: **198.51.100.10** (destination NAT to the DMZ web server 172.16.10.10, TCP 443 only).

## HA links

| Link | Purpose | PA-FW1 | PA-FW2 | Subnet |
|---|---|---|---|---|
| HA1 | Control: heartbeats, hellos, config sync | ethernet1/4 10.255.1.1 | ethernet1/4 10.255.1.2 | 10.255.1.0/30 |
| HA2 | Data: session and forwarding table sync | ethernet1/5 10.255.2.1 | ethernet1/5 10.255.2.2 | 10.255.2.0/30 |
| HA1 backup | Heartbeat backup over management | 192.168.100.11 | 192.168.100.12 | 192.168.100.0/24 |

HA1 and HA2 are direct point-to-point links (FW1 e1/4 to FW2 e1/4, FW1 e1/5 to FW2 e1/5). The 10.255.x.0/30 subnets are lab-only and never routed.

## Other hosts

| Device | Interface | IP / mask | Gateway | Role |
|---|---|---|---|---|
| ISP1 (IOSv) | Gi0/0 | 198.51.100.1/26 | - | Firewall-facing segment |
| ISP1 (IOSv) | Gi0/1 | 198.51.100.65/26 | - | Internet-host segment |
| Internet host (Linux) | eth0 | 198.51.100.100/26 | 198.51.100.65 | Simulated internet web server |
| DC-01 (Windows Server 2022) | NIC | 10.10.20.10/24 | 10.10.20.1 | AD DS, DNS, NTP for `acme.lab` |
| CLIENT-01 (Windows 10/11) | NIC | 10.10.10.50/24 | 10.10.10.1 | Domain-joined test client, DNS 10.10.20.10 |
| WEB-DMZ-01 (Linux) | eth0 | 172.16.10.10/24 | 172.16.10.1 | HTTPS web server |

The 198.51.100.0/24 range is split into two /26s so the ISP router really routes between the firewall segment and the internet host (the diagram labels stay as the playbook defines them).

## Core switch ports (vIOS-L2)

| Port | Mode | VLAN | Connects to |
|---|---|---|---|
| Gi0/0 | trunk | 10, 20 | PA-FW1 ethernet1/2 |
| Gi0/1 | trunk | 10, 20 | PA-FW2 ethernet1/2 |
| Gi0/2 | access | 10 | CLIENT-01 |
| Gi0/3 | access | 20 | DC-01 |

Starter configs for the ISP router and switch are in [`configs/lab-support.txt`](../configs/lab-support.txt).
