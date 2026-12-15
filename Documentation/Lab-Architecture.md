# Lab Architecture

## Logical data flow

```text
[Windows endpoint]
  Security / System / Application event channels
                 |
                 v
[Splunk Universal Forwarder]
  Windows Event Log input
                 |
          TCP 9997
                 |
                 v
[Splunk Enterprise receiver]
  Indexing -> SPL searches -> triage -> report
```

Optional Linux source:

```text
[Kali Linux]
  /var/log/auth.log or systemd journal
                 |
      approved collection method
                 |
                 v
[Splunk Enterprise]
```

## Components

| Component | Responsibility |
|---|---|
| Windows Event Log | Records endpoint and authentication events |
| Universal Forwarder | Reads configured event channels and forwards events |
| Splunk Enterprise | Receives, indexes, searches, and visualizes events |
| SOC L1 analyst | Validates alerts, investigates context, documents findings |

## Network notes
- TCP `9997` is a common Splunk-to-Splunk receiving port, but it must be enabled on the Enterprise instance.
- For a same-host setup, the receiver can be `127.0.0.1:9997`.
- For separate VMs, use the receiver's reachable IP address and ensure firewall rules allow the connection.
- Do not expose the receiving port to the public internet.

## Data considerations
Windows event records can contain usernames, hostnames, IP addresses, and other sensitive information. Sanitize evidence before publishing it.
