# Detection: Failed Logon Burst

## Purpose
Identify a concentration of Windows failed logon events that may warrant investigation.

## Data source
Windows Security event log, Event ID 4625.

## Example SPL
```spl
index=main EventCode=4625
| bin _time span=5m
| stats count as failures values(IpAddress) as source_ips by _time host TargetUserName
| where failures >= 5
| sort - failures
```

## Logic
Groups failed logons into five-minute windows by host and target account. Returns groups with five or more failures.

## Triage steps
1. Validate the host and account.
2. Review source IP, workstation, logon type, and failure reason.
3. Check for successful logons near the same time.
4. Determine whether the failures are caused by a user error, saved credentials, a service, or suspicious activity.
5. Record evidence and escalate unexplained activity.

## Limitations
- Threshold is illustrative and requires tuning.
- Field names may differ.
- Distributed attempts against one account or attempts against many accounts may require separate searches.
- A burst of failures does not prove a brute-force attack.
