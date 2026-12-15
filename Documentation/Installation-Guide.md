# Installation and Configuration Guide

> Follow this guide only on systems you own or are authorized to administer. Back up existing configuration files before editing them.

## 1. Enable receiving in Splunk Enterprise
1. Sign in to Splunk Enterprise.
2. Open **Settings → Forwarding and receiving → Configure receiving**.
3. Add a new receiving port: `9997`.
4. Confirm the receiver is enabled.

You can verify the listener from an elevated PowerShell window:

```powershell
Test-NetConnection 127.0.0.1 -Port 9997
```

Expected: `TcpTestSucceeded : True` when the receiver is listening locally.

## 2. Configure Universal Forwarder inputs
Open an elevated editor for:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

Review existing content first. Merge the following stanzas rather than deleting unrelated settings:

```ini
[WinEventLog://Security]
disabled = 0
index = main
renderXml = 1

[WinEventLog://System]
disabled = 0
index = main
renderXml = 1

[WinEventLog://Application]
disabled = 0
index = main
renderXml = 1
```

The Universal Forwarder service account must have permission to read the selected event channels. Security log access is particularly sensitive and may require appropriate service-account rights.

## 3. Configure forwarding
Review:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\outputs.conf
```

Example for a same-machine lab:

```ini
[tcpout]
defaultGroup = lab_receiver

[tcpout:lab_receiver]
server = 127.0.0.1:9997
```

If the file already contains output groups, reconcile the configuration instead of blindly replacing it.

## 4. Restart and verify the forwarder
Run PowerShell as Administrator:

```powershell
Restart-Service SplunkForwarder
Get-Service SplunkForwarder
```

Expected service status: `Running`.

Inspect effective configuration:

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool inputs list --debug
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool outputs list --debug
```

Confirm the WinEventLog stanzas and destination are present.

## 5. Search in Splunk
Set the time picker to **Last 24 hours** or a range that includes your test activity.

Start broad:

```spl
index=* earliest=-24h
| stats count by index sourcetype host
| sort - count
```

Then inspect Windows events:

```spl
index=main earliest=-24h
| head 20
```

If the index is different, use the index shown by the broad search.

## 6. Troubleshooting checklist
- Is Splunk Enterprise receiving enabled on port 9997?
- Does `Test-NetConnection` succeed?
- Is the Universal Forwarder service running?
- Does `btool inputs list --debug` show the WinEventLog stanzas?
- Does `btool outputs list --debug` show the correct receiver?
- Does the UF service account have permission to read Security events?
- Are the time picker and index correct?
- Review UF logs under `C:\Program Files\SplunkUniversalForwarder\var\log\splunk\`.
- Review Enterprise logs under the Splunk Enterprise installation's `var\log\splunk\` directory.

Useful searches after data arrives:

```spl
index=main EventCode=4624
```

```spl
index=main EventCode=4625
```

Field extraction can vary. Inspect raw events and confirm field names before relying on a detection.

## 7. Evidence
Capture:
- receiving port configuration (hide sensitive details if any);
- forwarder service status;
- sanitized `btool` output;
- Splunk search showing ingested events;
- raw event details with usernames and IPs redacted as needed.

Do not publish credentials, tokens, private keys, or unredacted logs.
