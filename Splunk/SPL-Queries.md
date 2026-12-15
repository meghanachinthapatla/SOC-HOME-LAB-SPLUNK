# SPL Queries – SOC L1 Starter Pack

> Run only after confirming events are being indexed. Replace `main` if your data uses another index. Confirm field names against your raw events before using detections operationally.

## 1. Data inventory
```spl
index=* earliest=-24h
| stats count by index sourcetype host
| sort - count
```

## 2. Recent Windows events
```spl
index=main earliest=-24h
| head 50
```

## 3. Successful logons (4624)
```spl
index=main EventCode=4624
| stats count by host TargetUserName
| sort - count
```

## 4. Failed logons (4625)
```spl
index=main EventCode=4625
| stats count by host TargetUserName
| sort - count
```

## 5. Failed logons by source address
```spl
index=main EventCode=4625
| stats count by IpAddress TargetUserName
| sort - count
```

## 6. Potential failed-logon burst
```spl
index=main EventCode=4625
| bin _time span=5m
| stats count as failures values(IpAddress) as source_ips by _time host TargetUserName
| where failures >= 5
| sort - failures
```

## 7. Account creation (4720)
```spl
index=main EventCode=4720
| table _time host SubjectUserName TargetUserName
| sort - _time
```

## 8. Account lockout (4740)
```spl
index=main EventCode=4740
| table _time host TargetUserName Caller_Computer_Name
| sort - _time
```

## 9. Security log cleared (1102)
```spl
index=main EventCode=1102
| table _time host SubjectUserName
| sort - _time
```

## 10. Privileged logon event (4672)
```spl
index=main EventCode=4672
| table _time host SubjectUserName
| sort - _time
```

## Notes
- Splunk field names may differ. Inspect raw XML and extracted fields.
- `IpAddress`, `TargetUserName`, `SubjectUserName`, and similar names may not be populated in every event.
- A threshold of five failures in five minutes is an illustrative lab threshold, not a universal security rule.
- Tune searches to reduce false positives and account for expected administrative activity.
