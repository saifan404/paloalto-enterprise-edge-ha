# Evidence still needed

Save each screenshot in `evidence/` with the exact file name below. Crop to the relevant pane, keep the hostname or prompt visible, and redact serial numbers, licence keys, auth codes and any non-lab IP before saving. Where the source is CLI output, also paste the text into the thread so it can go into the README as a code block.

| # | File | What it must show | How to capture | Done |
|---|---|---|---|---|
| 01 | `01-pnetlab-topology.png` | PNETLab canvas with all nodes running | PNETLab lab view, all nodes green | ☐ |
| 02 | `02-ha-state.png` | Both units in sync, one active, one passive | CLI on PA-FW1: `show high-availability state` (also Dashboard HA widget) | ☐ |
| 03 | `03-zones-interfaces.png` | Interface and zone table | CLI: `show interface all`; GUI: Network > Interfaces | ☐ |
| 04 | `04-nat-policy.png` | NAT rulebase | GUI: Policies > NAT | ☐ |
| 05 | `05-security-policy.png` | Security rulebase with App-ID and tags | GUI: Policies > Security | ☐ |
| 06 | `06-user-id-mapping.png` | IP-to-user mappings | CLI: `show user ip-user-mapping all` (after a domain user logs on to CLIENT-01) | ☐ |
| 07 | `07-traffic-log-allow-deny.png` | Allowed and denied sessions with rule names | GUI: Monitor > Logs > Traffic, add Rule column; browse the internet host, open https://198.51.100.10, try a blocked app (e.g. a BitTorrent client or SSH to 198.51.100.100) | ☐ |
| 08 | `08-decryption-log.png` | A decrypted session | GUI: Monitor > Logs > Decryption (or Traffic log, Decrypted column = yes); CLI: `show session all filter application ssl` | ☐ |
| 09 | `09-failover-ping.png` | Continuous ping across the failover, with Ctrl+C statistics | See `scripts/failover-test.md` | ☐ |
| 10 | `10-ha-after-failover.png` | Roles swapped | CLI on both: `show high-availability state` after runbook step 4.9 | ☐ |
| 11 | `11-system-log-failover.png` | HA events in the system log | GUI: Monitor > Logs > System, filter `( subtype eq ha )` | ☐ |

## CLI output to paste back (text, not just screenshots)

- `show high-availability state` (both units, before and after failover)
- `show interface all`
- `show routing route`
- `show session all filter application ssl`
- `show user ip-user-mapping all`
- `show system info | match sw-version` (PAN-OS version only; do not paste serial or licence lines)
- Failover numbers from `scripts/failover-test.md`

## Sanitised config export

On PA-FW1, after the lab works:

```
set cli config-output-format set
configure
show
```

Save the output to a text file and hand it over. It will be scrubbed (password hashes, certificate keys, serials) before it is committed as `configs/pa-fw1-running-sanitised.txt`.
