
# SOC Investigation Evidence

## 1. Evidence Overview

This folder documents the evidence collected and analysed during a simulated SOC investigation involving suspicious Windows authentication activity.

**Investigation Objective:** Identify repeated failed login attempts followed by a successful login and assess possible brute-force activity.

## 2. Evidence Inventory

| Evidence ID | Evidence Description | Source |
|---|---|---|
| EV-01 | Sample Windows authentication logs | `Sample-Logs/windows-authentication-logs.csv` |
| EV-02 | Splunk brute-force detection query | `Detection-Rules/brute-force-detection.spl` |
| EV-03 | Microsoft Sentinel KQL detection query | `Detection-Rules/brute-force-detection.kql` |
| EV-04 | SOC incident investigation report | `Investigation/incident-report.md` |

## 3. Key Investigation Findings

Analysis of the simulated Windows authentication logs identified:

- Four consecutive failed login attempts for the simulated user account `priyanka`.
- One subsequent successful login.
- Failed login attempts associated with Windows Event ID 4625.
- Successful login associated with Windows Event ID 4624.
- The activity originated from the same source IP address in the simulated dataset.

**Assessment:** The observed pattern is suspicious and may indicate brute-force activity. However, additional validation is required before confirming account compromise.

## 4. Detection Methods

Two detection queries were created:

### Splunk SPL
File: `Detection-Rules/brute-force-detection.spl`

Purpose:
- Identify repeated failed authentication attempts.
- Aggregate failed attempts by username and source IP.
- Highlight possible brute-force activity.

### Microsoft Sentinel KQL
File: `Detection-Rules/brute-force-detection.kql`

Purpose:
- Identify suspicious Windows authentication patterns.
- Correlate failed and successful authentication events.
- Support investigation through Microsoft Sentinel.

## 5. Investigation Report

Detailed findings, event timeline, analyst assessment, and recommended response actions are documented in:

`Investigation/incident-report.md`

## 6. Evidence Limitations

- All logs and investigation records are simulated.
- No real production systems or user accounts were investigated.
- Detection queries are sample portfolio queries and require validation in their respective SIEM environments.
- No actual account compromise has been established.

## 7. Recommended Analyst Actions

1. Validate the successful login with the account owner.
2. Review the source IP and authentication history.
3. Check for additional suspicious authentication events.
4. Review endpoint and network activity around the incident.
5. Escalate to the incident response team if unauthorized access is suspected.

## 8. Project Disclaimer

This evidence repository is created exclusively for educational, SOC analyst practice, and cybersecurity portfolio purposes.
