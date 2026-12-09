# Palo Alto enterprise edge with HA and a zero-downtime cutover runbook

**Problem:** a mid-sized company's internet edge is a single point of failure, and firewall maintenance means downtime.
**Built:** Acme Corp's internet edge on an active/passive Palo Alto VM-Series HA pair with zone-based App-ID policy, NAT, User-ID, threat profiles and SSL decryption, plus a written change runbook (MOP).
**Result:** planned failover measured at <measured value> lost pings and <measured value> failed HTTPS requests. *(Lab in progress: results are filled in only from measured output.)*

**Skills and tools:** Palo Alto NGFW (PAN-OS 11.1.16-h14) · High availability · App-ID · NAT · User-ID · SSL forward-proxy decryption · Threat Prevention / URL Filtering · Zone protection · Change management (MOP) · PNETLab · Cisco IOSv / vIOS-L2 · Windows Server AD

## Architecture

```mermaid
flowchart TB
    NET["Internet host<br/>198.51.100.100"] --- ISP["ISP1 router (IOSv)<br/>198.51.100.1"]
    ISP --- FW1["PA-FW1 (active)"]
    ISP --- FW2["PA-FW2 (passive)"]
    FW1 <-->|HA1 / HA2| FW2
    FW1 --- SW["Core switch (vIOS-L2)"]
    FW2 --- SW
    SW --- USERS["Users VLAN 10<br/>10.10.10.0/24"]
    SW --- SRV["Servers VLAN 20<br/>10.10.20.0/24 (AD/DNS)"]
    FW1 --- DMZ["DMZ 172.16.10.0/24<br/>web server"]
    FW2 --- DMZ
```

| Firewall interface | Zone | IP | VLAN |
|---|---|---|---|
| ethernet1/1 | untrust | 198.51.100.2/26 | - |
| ethernet1/2.10 | trust-users | 10.10.10.1/24 | 10 |
| ethernet1/2.20 | trust-servers | 10.10.20.1/24 | 20 |
| ethernet1/3 | dmz | 172.16.10.1/24 | - |
| ethernet1/4 / 1/5 | HA1 / HA2 | 10.255.1.0/30 / 10.255.2.0/30 | - |

Published web address: 198.51.100.10 (TCP 443 only, to 172.16.10.10). Full addressing and HA link tables: [docs/topology.md](docs/topology.md). All public-looking addresses are RFC 5737 documentation ranges.

## What I built

1. **Topology** in PNETLab: two PA VM-Series, ISP router, core switch, AD/DNS server, Windows client, DMZ web server and an internet host.
2. **Base firewall config** ([configs/pa-fw1-set.txt](configs/pa-fw1-set.txt)): management hardening, four zones, subinterfaces, default route, zone protection on untrust.
3. **NAT:** dynamic IP and port for users and servers; destination NAT publishing the DMZ web server on 443 only; U-turn NAT for internal users.
4. **Security policy:** App-ID with `application-default` on every allow rule, named `<src>-to-<dst>-<purpose>`, tagged, with a profile group (AV, anti-spyware, vulnerability, URL filtering) and an explicit logged deny-all.
5. **Identity:** agentless User-ID via WMI to the domain controller; SSH to servers allowed only for the `IT-Admins` group.
6. **Decryption:** SSL forward proxy for users with a lab root CA, and a no-decrypt rule for financial services.
7. **HA** ([configs/ha-set.txt](configs/ha-set.txt)): active/passive, HA1 and HA2 links, link and path monitoring, preemption disabled.
8. **Planned failover** following the MOP in [docs/runbook.md](docs/runbook.md), with impact measured as in [scripts/failover-test.md](scripts/failover-test.md).

Why these choices: [docs/design-decisions.md](docs/design-decisions.md).

## Verification

| Test | Command | Evidence |
|---|---|---|
| Lab running | PNETLab canvas | ![TODO: PNETLab canvas with all nodes running](evidence/01-pnetlab-topology.png) |
| HA synchronised | `show high-availability state` | ![TODO: both units in sync, one active, one passive](evidence/02-ha-state.png) |
| Interfaces and zones | `show interface all` | ![TODO: interface and zone table](evidence/03-zones-interfaces.png) |
| NAT policy | Policies > NAT | ![TODO: NAT rulebase](evidence/04-nat-policy.png) |
| Security policy | Policies > Security | ![TODO: security rulebase with App-ID and tags](evidence/05-security-policy.png) |
| User-ID | `show user ip-user-mapping all` | ![TODO: IP-to-user mappings](evidence/06-user-id-mapping.png) |
| Allow and deny | Monitor > Logs > Traffic | ![TODO: allowed and denied sessions with rule names](evidence/07-traffic-log-allow-deny.png) |
| Decryption | `show session all filter application ssl` | ![TODO: decrypted session](evidence/08-decryption-log.png) |
| Failover impact | `ping -t 198.51.100.100` | ![TODO: continuous ping across the failover](evidence/09-failover-ping.png) |
| Roles swapped | `show high-availability state` | ![TODO: roles swapped after failover](evidence/10-ha-after-failover.png) |
| HA events | Monitor > Logs > System `( subtype eq ha )` | ![TODO: HA events in the system log](evidence/11-system-log-failover.png) |

## Results

| Measure | Value |
|---|---|
| Ping lost during planned failover | <measured value> of <measured value> sent |
| Longest consecutive ping loss | <measured value> |
| HTTPS requests failed during failover | <measured value> of <measured value> |
| Sessions carried over (before / after) | <measured value> / <measured value> |

## Limitations and what I would do in production

- Lab only: one ISP, VM-Series on a single PNETLab host, no real internet traffic or load.
- Zone protection thresholds are starting values, not tuned from a traffic baseline.
- Predefined threat profiles are used; production would tune them and add WildFire, DNS Security and Advanced URL Filtering.
- Production would add Panorama, dual ISPs, GlobalProtect, MFA for admins and SIEM forwarding (see [design decisions](docs/design-decisions.md)).

## How this maps to real-world work

Edge firewall pairs carry every user and customer connection, so the work is less about the first build and more about changing them safely. This project mirrors that: least-privilege App-ID policy that explains itself in the logs, HA designed for predictable failover, and a method of procedure with pre-checks, success criteria and rollback, the same discipline used for chassis replacements and policy migrations in production networks.

## Repository layout

```
docs/topology.md           diagram, interface, HA and host tables
docs/runbook.md            MOP for the planned failover
docs/design-decisions.md   why each design choice
configs/pa-fw1-set.txt     base config (set commands)
configs/ha-set.txt         HA config for both units
configs/lab-support.txt    ISP router, switch and server starters
scripts/failover-test.md   how failover impact is measured
evidence/                  screenshots (see EVIDENCE-TODO.md)
```

Licence: [MIT](LICENSE)
