# SOC Incident Investigation Report

## 1. Incident Summary

| Field | Details |
|---|---|
| Incident Name | Potential Brute-Force Login Activity |
| Incident Type | Suspicious Windows Authentication |
| Severity | Medium – Requires Validation |
| Status | Investigated – Simulated Lab |
| Affected Host | WIN-DC01 |
| Affected User | priyanka |
| Source IP | 192.168.1.50 |
| Event IDs | 4625, 4624 |

## 2. Investigation Objective

To identify repeated failed Windows authentication attempts followed by a successful login and assess whether the activity indicates possible brute-force behaviour.

## 3. Evidence Analysed

The following evidence was reviewed:

- Sample Windows authentication logs (CSV).
- Windows Event ID 4625 – Failed logon.
- Windows Event ID 4624 – Successful logon.
- Splunk brute-force detection query.
- Microsoft Sentinel KQL detection query.

## 4. Investigation Findings

The simulated authentication logs showed:

- Four consecutive failed login attempts for user `priyanka`.
- All four failed attempts originated from `192.168.1.50`.
- The affected hostname was `WIN-DC01`.
- A successful login was recorded immediately after the failed attempts.
- The successful login used the same username and source IP.

### Event Timeline

| Time | Event ID | Activity |
|---|---|---|
| 09:00:00 | 4625 | Failed login |
| 09:00:15 | 4625 | Failed login |
| 09:00:30 | 4625 | Failed login |
| 09:00:45 | 4625 | Failed login |
| 09:01:00 | 4624 | Successful login |

*Date: 12 December 2026 (simulated log data).*

## 5. Detection Analysis

The detection logic identifies:

- Four or more failed authentication attempts.
- A subsequent successful authentication.
- Matching username, source IP and hostname.

Detection tools considered:

- Splunk Search Processing Language (SPL).
- Microsoft Sentinel Kusto Query Language (KQL).

## 6. Analyst Assessment

The observed pattern is suspicious and consistent with possible brute-force activity.

However, the available simulated records alone do not establish whether the successful authentication was unauthorised or whether an account was compromised.

Additional validation is required.

## 7. Recommended Actions

1. Verify the login activity with the account owner.
2. Review authentication logs for additional suspicious activity.
3. Check source IP reputation and associated network activity.
4. Review account activity and privilege changes.
5. Reset credentials if unauthorised access is confirmed.
6. Escalate the incident according to the organisation's SOC procedure.

## 8. Final Conclusion

The simulated investigation identified four consecutive failed login attempts followed by one successful login from the same source IP.

The activity was classified as Potential Brute-Force Activity – Requires Further Investigation.

This project demonstrates basic Windows authentication log analysis, detection logic, evidence documentation and SOC incident reporting.

## 9. Disclaimer

All logs, usernames, IP addresses and investigation findings in this repository are simulated and created exclusively for educational and cybersecurity portfolio purposes. They do not represent a real security incident.
