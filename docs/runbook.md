# Method of procedure: planned HA failover maintenance

| Field | Value |
|---|---|
| Change title | Planned failover of the Acme Corp internet edge firewall pair |
| Devices | PA-FW1 (currently active), PA-FW2 (currently passive) |
| Change type | Standard, pre-approved maintenance (lab simulation) |
| Window | 30 minutes |
| Expected impact | Brief packet loss during role change; existing sessions should survive via HA2 session sync |
| Rollback time | Under 5 minutes |

## 1. Change summary

Move traffic from PA-FW1 to PA-FW2 so PA-FW1 can be maintained (for example, a PAN-OS upgrade), confirm PA-FW2 carries all traffic, then return PA-FW1 to service. Preemption is disabled, so PA-FW2 stays active after PA-FW1 recovers until a second planned failover moves traffic back.

## 2. Risk and mitigation

| Risk | Likelihood | Mitigation |
|---|---|---|
| Peers not synchronised, PA-FW2 takes over with stale config | Low | Pre-check confirms running config synchronised |
| Session table not synchronised, user sessions reset | Low | Pre-check confirms HA2 state sync is up |
| Upstream switch or ISP keeps the old MAC/ARP entry | Medium | PAN-OS sends gratuitous ARP on failover; verify ARP on ISP1 |
| PA-FW2 has a failed link or path monitor | Low | Pre-check confirms no monitor failures on the passive unit |

## 3. Pre-checks (run on both units, save the output)

| # | Command | Expected result |
|---|---|---|
| P1 | `show high-availability state` | Local and peer states are active / passive; "Running Configuration: synchronized" |
| P2 | `show high-availability state-synchronization` | HA2 state sync up, no errors |
| P3 | `show high-availability link-monitoring` | All monitored links up on both units |
| P4 | `show high-availability path-monitoring` | 198.51.100.1 reachable |
| P5 | `show session info` | Note the number of active sessions |
| P6 | `show routing route` | Default route 0.0.0.0/0 via 198.51.100.1 on ethernet1/1 |
| P7 | `show jobs all` | No commit or install job running |

Start the impact measurement from [`scripts/failover-test.md`](../scripts/failover-test.md) before step 4.1.

**Go / no-go:** proceed only if P1 to P4 all pass.

## 4. Implementation

| Step | Where | Action | Verify |
|---|---|---|---|
| 4.1 | PA-FW1 | `request high-availability state suspend` | PA-FW1 shows `suspended` |
| 4.2 | PA-FW2 | `show high-availability state` | PA-FW2 shows `active` |
| 4.3 | PA-FW2 | `show session info` | Session count similar to P5 (sessions carried over) |
| 4.4 | CLIENT-01 | Browse http://198.51.100.100 and https://198.51.100.10 | Both load |
| 4.5 | PA-FW2 | Monitor > Logs > Traffic | New sessions logged by PA-FW2 with expected rule names |
| 4.6 | PA-FW2 | Monitor > Logs > System, filter `( subtype eq ha )` | HA state-change events recorded |
| 4.7 | - | Maintenance on PA-FW1 (in this lab: none, or a reboot) | - |
| 4.8 | PA-FW1 | `request high-availability state functional` | PA-FW1 returns as `passive` (no preemption) |
| 4.9 | Both | `show high-availability state` | PA-FW2 active, PA-FW1 passive, config synchronised |

Stop the impact measurement after step 4.9 and record the numbers.

## 5. Success criteria

- PA-FW2 became active and passed traffic for users, servers and the published DMZ site.
- Lost pings and failed curl requests are recorded as measured (see `scripts/failover-test.md`).
- PA-FW1 rejoined as passive with config synchronised.
- No unexpected deny entries in the traffic log for allowed applications.

## 6. Rollback

Use if PA-FW2 does not become active, or traffic fails on PA-FW2 for more than 2 minutes.

1. On PA-FW1: `request high-availability state functional`.
2. On PA-FW2: `request high-availability state suspend` (forces traffic back to PA-FW1).
3. On PA-FW1: `show high-availability state` shows `active`; repeat test 4.4.
4. On PA-FW2: `request high-availability state functional` once the fault is understood.
5. Record the cause in the change record before any new attempt.

## 7. Post-checks

| # | Command | Expected |
|---|---|---|
| C1 | `show high-availability state` | One active, one passive, synchronised |
| C2 | `show high-availability state-synchronization` | No errors |
| C3 | `show routing route` | Default route present on the active unit |
| C4 | `show session info` | Session count back to normal level |
| C5 | Monitor > Logs > System | No HA errors after step 4.9 |

Close the change with the measured results and screenshots `09` to `11` from [`EVIDENCE-TODO.md`](../EVIDENCE-TODO.md).
