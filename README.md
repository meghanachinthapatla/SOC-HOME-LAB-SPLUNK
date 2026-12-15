# SOC L1 Home Lab – SIEM Monitoring & Threat Detection

A hands-on SOC L1 learning project using Windows Event Logs, Splunk Universal Forwarder, Splunk Enterprise, and optional Kali Linux log analysis.

> **Project status:** This repository currently contains the lab blueprint, configuration examples, SPL searches, detection-rule documentation, and a simulated incident report. The Windows-to-Splunk ingestion path must be validated in the local environment before claiming that live events are being collected.

## Objectives

- Understand and collect Windows Security, System, and Application events.
- Configure a Splunk Universal Forwarder to send endpoint events to Splunk Enterprise.
- Search authentication activity using SPL.
- Review suspicious patterns and document investigation findings.
- Practice SOC L1 triage, escalation, and incident reporting.
- Extend monitoring to Linux authentication logs.

## Lab architecture

```text
Windows endpoint
  ├── Security event log
  ├── System event log
  └── Application event log
          |
          v
Splunk Universal Forwarder
          |
          | TCP 9997
          v
Splunk Enterprise
  ├── Event indexing
  ├── SPL searches
  ├── Detection logic
  └── Investigation and incident reports

Optional extension:
Kali Linux authentication logs -> approved collection method -> Splunk
```

## Tools and technologies

- Windows Event Viewer / Windows Event Logging
- Splunk Enterprise
- Splunk Universal Forwarder
- PowerShell
- SPL (Search Processing Language)
- Kali Linux (optional extension)
- Git and GitHub

## Repository structure

```text
SOC-HOME-LAB-SPLUNK/
├── README.md
├── Documentation/
│   ├── Project-Overview.md
│   ├── Lab-Architecture.md
│   ├── Installation-Guide.md
│   └── Investigation-Workflow.md
├── Windows-Event-Logs/
│   ├── Important-Event-IDs.md
│   └── Event-ID-4624-4625.md
├── Splunk/
│   ├── inputs.conf.example
│   ├── outputs.conf.example
│   └── SPL-Queries.md
├── Detection-Rules/
│   ├── Failed-Logon-Burst.md
│   ├── Account-Creation.md
│   └── Security-Log-Cleared.md
├── Incident-Reports/
│   ├── TEMPLATE.md
│   └── SAMPLE-SIMULATED-Failed-Logons.md
└── Screenshots/
    └── README.md
```

## Setup overview

1. Install Splunk Enterprise and Splunk Universal Forwarder on the Windows lab endpoint, or use separate lab machines.
2. Enable receiving in Splunk Enterprise on TCP port `9997`.
3. Configure the Universal Forwarder to monitor Windows event logs and forward them to the Enterprise receiver.
4. Restart the forwarder service.
5. Verify the receiver port, forwarder configuration, and incoming events.
6. Run the SPL searches in [Splunk/SPL-Queries.md](Splunk/SPL-Queries.md).
7. Generate safe test activity on your own lab machine and document what actually happened.

See the [Installation Guide](Documentation/Installation-Guide.md) and [Investigation Workflow](Documentation/Investigation-Workflow.md).

## Example Windows Event IDs

| Event ID | Meaning | SOC use |
|---|---|---|
| 4624 | Successful logon | Establish expected logon patterns |
| 4625 | Failed logon | Investigate repeated authentication failures |
| 4634 | Logoff | Correlate session activity |
| 4648 | Logon using explicit credentials | Review unusual credential use |
| 4672 | Special privileges assigned to new logon | Review privileged sessions |
| 4720 | User account created | Review unexpected account creation |
| 4726 | User account deleted | Review unexpected account deletion |
| 4740 | User account locked out | Investigate repeated failures / lockouts |
| 1102 | Audit log cleared | Investigate possible log tampering |

Event availability and field names depend on Windows audit policy, event version, and Splunk parsing.

## Validation checklist

- [ ] Splunk Enterprise receiving is enabled on TCP `9997`.
- [ ] `Test-NetConnection 127.0.0.1 -Port 9997` succeeds on the host where the receiver is running.
- [ ] Universal Forwarder service is running.
- [ ] `btool inputs list --debug` shows the intended WinEventLog inputs.
- [ ] `btool outputs list --debug` shows the intended receiver.
- [ ] Splunk search time range includes the test period.
- [ ] At least one Windows event is visible in Splunk.
- [ ] SPL fields used by detections are confirmed against raw events.
- [ ] Screenshots are captured with sensitive information redacted.

## Security and privacy

This repository is intended for a controlled lab. Do not commit passwords, tokens, private keys, personal data, raw security logs containing sensitive details, or unredacted screenshots. Use sanitized examples. Do not expose the Splunk receiving port to the public internet.

## Portfolio statement

After completing and validating the lab, you can describe it accurately on your resume:

> Built a home-based SOC monitoring lab using Windows Event Logs, Splunk Universal Forwarder, and Splunk Enterprise; developed SPL searches for authentication monitoring; investigated simulated security events; and documented triage findings and incident reports.

Only claim activities you personally completed and verified. The sample incident report in this repository is explicitly simulated.

## Learning outcomes

- Endpoint log collection and SIEM ingestion fundamentals
- Windows authentication event interpretation
- SPL searching, filtering, aggregation, and time bucketing
- Entry-level alert triage and evidence documentation
- Clear incident reporting and escalation
