# Detection: New Local or Domain Account Created

## Purpose
Highlight Windows account-creation events for review.

## Data source
Windows Security event log, Event ID 4720.

## Example SPL
```spl
index=main EventCode=4720
| table _time host SubjectUserName TargetUserName
| sort - _time
```

## Triage steps
1. Identify the account that initiated the creation.
2. Identify the newly created account.
3. Confirm whether the change was approved.
4. Review nearby group-membership or privilege events where available.
5. Document the result and escalate unexpected account creation.

## Limitations
Event 4720 alone does not establish whether the account is local or domain-based or whether the activity is malicious. Validate the endpoint and event details.
