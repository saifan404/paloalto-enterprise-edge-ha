# Measuring failover impact

Two tests run on CLIENT-01 (10.10.10.50) at the same time, started before runbook step 4.1 and stopped after step 4.9.

## Test 1: continuous ping to the internet host

Open **Command Prompt**:

```bat
ping -t 198.51.100.100
```

Windows sends one echo request per second, so each lost reply is roughly one second of outage.

When the runbook is finished, press **Ctrl+C**. Windows prints the statistics, for example `Packets: Sent = N, Received = N, Lost = N`. Screenshot that window (`evidence/09-failover-ping.png`) and write down:

- Sent
- Lost
- Longest run of consecutive `Request timed out.` lines

Optional timestamped log in **PowerShell** (no summary line, so count timeouts afterwards):

```powershell
ping -t 198.51.100.100 | ForEach-Object { "{0} {1}" -f (Get-Date -Format HH:mm:ss.fff), $_ } | Tee-Object -FilePath ping-log.txt
# after Ctrl+C:
(Select-String -Path ping-log.txt -Pattern 'timed out|unreachable').Count
```

## Test 2: continuous HTTPS check to the DMZ site via NAT

Open a second **PowerShell** window. `curl.exe` ships with Windows 10 and 11.

```powershell
while ($true) {
    $t = Get-Date -Format HH:mm:ss.fff
    $code = curl.exe -sk -o NUL -w "%{http_code}" --max-time 2 https://198.51.100.10/
    "$t $code" | Tee-Object -FilePath curl-log.txt -Append
    Start-Sleep -Milliseconds 500
}
```

Stop with **Ctrl+C**, then count:

```powershell
$all  = (Get-Content curl-log.txt).Count
$fail = (Select-String -Path curl-log.txt -Pattern ' 200$' -NotMatch).Count
"Requests: $all  Failed: $fail"
```

A failed request shows code `000` (timeout or reset). Each request is about 0.5 to 2.5 seconds apart, so report the count and the first and last failure timestamps rather than converting to seconds.

## What to send back

Paste these into the thread (no screenshots needed for the numbers):

| Measure | Value |
|---|---|
| Ping sent / lost | |
| Longest consecutive ping loss | |
| curl requests / failed | |
| First and last curl failure time | |
| PAN-OS version on both units | |

Only these measured values go into the README results.
