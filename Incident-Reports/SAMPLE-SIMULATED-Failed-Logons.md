# Sample Incident Report – Repeated Failed Logons

> **SIMULATED TRAINING EXAMPLE.** The values below are fictional and are not evidence from the user's computer or a real incident.

## Case details
- Case ID: LAB-IR-001
- Date/time observed: 2026-01-15 10:05–10:10 UTC (simulated)
- Analyst: SOC L1 Lab Analyst
- Host: WIN-LAB-01 (fictional)
- Data source: Windows Security log
- Event ID: 4625
- Proposed severity: Medium, pending validation
- Status: Closed – simulated exercise

## Summary
A simulated search identified seven failed logon events for the fictional account `lab.user` on `WIN-LAB-01` within a five-minute window. The pattern requires investigation but does not, by itself, prove a brute-force attack.

## Evidence
Example SPL:
```spl
index=main EventCode=4625
| bin _time span=5m
| stats count as failures values(IpAddress) as source_ips by _time host TargetUserName
| where failures >= 5
```

Simulated finding:
- Host: WIN-LAB-01
- Target account: lab.user
- Failed attempts: 7
- Window: 5 minutes
- Source: 192.0.2.25 (documentation-only TEST-NET address)

## Investigation
1. Confirmed the example events were all Event ID 4625.
2. Reviewed the target account and source address in the simulated records.
3. Checked for a nearby successful logon in the exercise dataset.
4. Considered mistyped credentials and stale saved credentials as benign explanations.
5. No additional evidence was supplied to confirm malicious activity.

## Assessment
- Disposition: Suspicious / inconclusive in this training scenario.
- Rationale: Repeated failures crossed the illustrative threshold. There is insufficient context to attribute the activity to an attacker.
- Confidence: Low.

## Actions and recommendations
- Preserve the relevant event records.
- Verify with the account owner or lab administrator whether the activity was expected.
- Review related successful logons and other hosts for the same source.
- Escalate if activity is unexplained or continues.

## Closure notes
Closed as a simulated training exercise. No real endpoint action was performed.
