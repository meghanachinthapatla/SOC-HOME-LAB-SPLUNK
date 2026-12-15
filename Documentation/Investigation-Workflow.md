# SOC L1 Investigation Workflow and Troubleshooting

## Triage checklist
For each alert or suspicious event, record:
- Event timestamp and timezone
- Hostname
- Event ID and channel
- Account / target account
- Source address and workstation, if present
- Logon type, if relevant
- Related events before and after the alert
- Whether the activity is expected
- Evidence and query used
- Disposition: benign, suspicious, confirmed incident, or inconclusive
- Escalation and recommended next steps

## Authentication investigation
For a failed logon (4625):
1. Confirm the event is from the expected endpoint.
2. Review target account, source address, workstation, and failure reason where available.
3. Search for nearby successful logons (4624).
4. Look for repeated failures across a short time window.
5. Check whether the account is a service account or a known user.
6. Escalate if activity is unexplained or indicates possible account compromise.

For a successful logon (4624):
1. Confirm the account and host.
2. Review logon type and source information.
3. Compare with expected user behavior and maintenance activity.
4. Correlate with privilege assignment (4672) and explicit credential use (4648), if relevant.

## Troubleshooting no events in Splunk
1. Confirm the search time range includes the event time.
2. Search all indexes to discover where data is landing:
   ```spl
   index=* earliest=-24h | stats count by index sourcetype host
   ```
3. Confirm the Enterprise receiver is enabled on TCP 9997.
4. Test the local port with `Test-NetConnection`.
5. Confirm the UF service is running.
6. Inspect effective inputs and outputs using `splunk.exe btool ... --debug`.
7. Check UF and Enterprise internal logs for connection, permission, or parsing errors.
8. Confirm the UF service account can read the Windows event channels.

## Escalation
A SOC L1 analyst should not assume malicious intent from one event alone. Preserve evidence, record uncertainty, and escalate according to the organization's process. Do not disable accounts, isolate endpoints, or delete data unless explicitly authorized by the lab procedure.
