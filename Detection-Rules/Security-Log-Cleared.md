# Detection: Windows Security Audit Log Cleared

## Purpose
Identify Security audit log clearing for immediate review.

## Data source
Windows Security event log, Event ID 1102.

## Example SPL
```spl
index=main EventCode=1102
| table _time host SubjectUserName
| sort - _time
```

## Triage steps
1. Confirm the endpoint and event timestamp.
2. Identify the account associated with the event.
3. Determine whether approved maintenance or troubleshooting explains it.
4. Review surrounding administrative logons and system changes.
5. Preserve available evidence and escalate unexplained activity.

## Limitations
A log-clearing event is important but context is essential. Logging gaps may also result from retention, collection, or configuration problems.
