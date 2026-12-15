# Project Overview

## Project title
SOC L1 Home Lab – SIEM Monitoring & Threat Detection

## Problem statement
Organizations generate large volumes of endpoint events. A SOC analyst needs to identify relevant activity, distinguish expected behavior from suspicious patterns, gather supporting evidence, and communicate findings clearly.

This lab simulates a small endpoint-monitoring workflow using Windows event logs and Splunk.

## Scope
### In scope
- Windows Security, System, and Application event collection.
- Forwarding Windows events to Splunk Enterprise.
- Authentication-event searches and basic detections.
- Triage notes and incident reporting.
- Optional Linux authentication-log analysis.

### Out of scope
- Production monitoring or enterprise-scale deployment.
- Guaranteed detection of every attack technique.
- Automated containment or endpoint response.
- Testing against systems without authorization.

## Success criteria
1. Windows event data is visible in Splunk.
2. Raw events are reviewed before relying on parsed fields.
3. Searches return expected results for controlled test events.
4. Detection logic has documented assumptions and limitations.
5. A sample incident report records evidence, impact assessment, and next steps.

## Analyst workflow
1. Monitor: review incoming events and alerts.
2. Validate: confirm event time, host, account, source address, and event details.
3. Triage: assess whether the activity is expected, suspicious, or inconclusive.
4. Investigate: correlate related events and check surrounding activity.
5. Escalate: follow the lab's defined severity and escalation process.
6. Document: record evidence, actions, outcome, and recommendations.
