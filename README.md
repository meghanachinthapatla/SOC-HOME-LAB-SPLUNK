# SOC L1 Home Lab – SIEM Monitoring & Threat Detection

A hands-on, portfolio-ready home lab demonstrating entry-level Security Operations Center (SOC) workflows with Windows Event Logs, Splunk Universal Forwarder (UF), Splunk Enterprise, and optional Kali Linux log analysis.

> **Project status:** Lab blueprint and starter content. The Windows-to-Splunk ingestion path must be validated in the local environment before claiming that live events are being collected. Detection searches are examples and may require field-name adjustments based on the event data actually ingested.

## Objectives

- Collect and review Windows Security, System, and Application events.
- Forward endpoint events to Splunk Enterprise.
- Search authentication activity and identify suspicious patterns.
- Triage findings, document evidence, and produce concise incident reports.
- Extend monitoring to Linux authentication logs.

## Lab architecture

```text
Windows 11 endpoint
  ├── Security event log
  ├── System event log
  └── Application event log
          |
          v
Splunk Universal Forwarder
          |
          | TCP 9997 (configured receiving port)
          v
Splunk Enterprise
  ├── Index: main (starter example; use a dedicated index if desired)
  ├── SPL searches
  ├── Detection logic
  └── Investigation / incident reports

Optional extension:
Kali Linux authentication logs ──> approved log collection method ──> Splunk
```

## Tools and technologies

- Windows 11 Event Viewer / Windows Event Logging
- Splunk Enterprise
- Splunk Universal Forwarder
- PowerShell
- SPL (Search Processing Language)
- Kali Linux (optional extension)
- Git and GitHub

## Repository map

```text
SOC-L1-Home-Lab-Splunk/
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
├── Screenshots/
│   └── README.md
└── .gitignore
```

## Setup overview

1. Install Splunk Enterprise and Splunk Universal Forwarder on the Windows lab endpoint (or use separate lab machines).
2. Enable receiving in Splunk Enterprise on TCP port `9997`.
3. Configure the Universal Forwarder to monitor Windows event logs and send data to the Enterprise receiver.
4. Restart the forwarder service.
5. Verify the receiver port, forwarder configuration, and incoming events.
6. Run the SPL searches in `Splunk/SPL-Queries.md`.
7. Generate safe test activity on your own lab machine and document what actually happened.

See [Installation Guide](Documentation/Installation-Guide.md) and [Troubleshooting](Documentation/Investigation-Workflow.md).

## Starter configuration

Example files are provided in `Splunk/`. They are templates, not proof of successful collection. Review paths, receiver address, index, permissions, and existing configuration before applying them. Do not overwrite an existing configuration blindly.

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

This repository is intended for a controlled lab. Do not commit passwords, tokens, private keys, personal data, raw security logs containing sensitive details, or unredacted screenshots. Use sanitized examples. Keep the repository public only after reviewing every file.

## Portfolio statement

After completing and validating the lab, describe it accurately on your resume, for example:

> Built a home-based SOC monitoring lab using Windows Event Logs, Splunk Universal Forwarder, and Splunk Enterprise; developed SPL searches for authentication monitoring; investigated simulated security events; and documented triage findings and incident reports.

Only claim activities you have personally completed and verified.

## Learning outcomes

- Basic endpoint log collection and SIEM ingestion
- Windows authentication event interpretation
- SPL searching, filtering, aggregation, and time bucketing
- Entry-level alert triage and evidence documentation
- Clear incident reporting and escalation
