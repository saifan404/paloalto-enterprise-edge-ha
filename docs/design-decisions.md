# Design decisions

## Why active/passive HA

- **Simple to operate and reason about.** One unit owns every session, so troubleshooting, logging and NAT behave exactly as on a single firewall.
- **No asymmetric routing.** Active/active needs session owner and setup settings plus careful routing to avoid asymmetric flows. An internet edge with one ISP gains little from it.
- **Session synchronisation over HA2** lets established sessions survive a planned failover.
- **Preemption disabled.** A recovered unit does not pull traffic back on its own, which would cause a second, unplanned outage. Traffic moves back only through a planned change.
- **Link and path monitoring** catch the failures that matter at the edge: a dead untrust or trunk link, or an ISP gateway that stops answering while the link stays up.
- **Heartbeat backup over management** prevents split-brain if the HA1 link fails while both units are healthy.

## Why App-ID with service application-default

- Port-based rules allow anything that uses an open port. App-ID identifies the application whatever the port, so `ssl` on 443 is allowed and SSH tunnelled over 443 is not.
- `application-default` restricts each application to its standard ports. This blocks evasive use of non-standard ports without a separate service object per rule.
- Rules never use `application any` or `service any` for allows. Only the final cleanup rule matches any.
- Rule names follow `<src-zone>-to-<dst-zone>-<purpose>` and carry tags, so the traffic log explains itself during an incident or audit.

## Why an explicit deny-all rule with logging

- The predefined `interzone-default` rule denies but does not log. Without logs, a blocked application looks like a network fault.
- A named cleanup rule logging at session end gives evidence for troubleshooting, for tuning new allow rules, and for audits that ask "what was denied, and why".
- Logging at session end only (not start) keeps log volume reasonable.

## Other choices

- **Zone protection on untrust only.** Flood and reconnaissance protection belongs where untrusted traffic enters. Thresholds here are starting values; production thresholds should come from a measured traffic baseline.
- **User-ID agentless (WMI).** No agent to install on the domain controller in a small lab. Group-based rules (IT-Admins only for SSH) show identity-based access control, not IP-based.
- **Decryption with a no-decrypt category.** Without decryption, threat profiles cannot inspect most web traffic. Financial services are excluded for privacy, which is how most organisations scope it.
- **U-turn NAT** lets internal users reach the DMZ site by its public address, so one URL works inside and outside.

## What production would add

- **Panorama** for central policy, templates, log collection and consistent HA pair management.
- **Full threat licences in production use:** Advanced Threat Prevention, Advanced URL Filtering, WildFire and DNS Security, with tuned profiles rather than predefined ones.
- **GlobalProtect** for remote users, with HIP checks and the same User-ID based policy.
- **Dual ISPs** with policy-based forwarding or ECMP, and BGP to the providers.
- **Out-of-band management network**, admin authentication via RADIUS/SAML with MFA, and role-based admin profiles.
- **Syslog / SIEM forwarding** for traffic, threat and system logs, plus alerts on HA state changes.
- **Policy Optimizer** reviews to remove unused rules and tighten App-ID over time.
