# Important Windows Security Event IDs

| Event ID | Description | Initial SOC review |
|---|---|---|
| 4624 | Successful logon | Account, host, logon type, source |
| 4625 | Failed logon | Target account, source, failure reason |
| 4634 | Logoff | Session context and timeline |
| 4648 | Logon using explicit credentials | Process, account, target server |
| 4672 | Special privileges assigned to new logon | Account and reason for elevated privileges |
| 4720 | User account created | Who created it and whether authorized |
| 4726 | User account deleted | Who deleted it and change approval |
| 4740 | User account locked out | Caller computer and preceding failures |
| 1102 | Security audit log cleared | Who cleared it and surrounding activity |

Event IDs are starting points, not proof of malicious activity. Availability depends on audit policy and system configuration. Validate event details in Event Viewer or the raw Splunk event.
