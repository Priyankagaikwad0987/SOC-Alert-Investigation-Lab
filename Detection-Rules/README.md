# Detection Rules

This folder contains detection queries for identifying suspicious Windows authentication activity.

## Detection Objective

Identify repeated failed login attempts followed by a successful login.

## Detection Logic

- Windows Event ID 4625: Failed logon
- Windows Event ID 4624: Successful logon
- Multiple failed attempts from the same source IP may indicate brute-force activity.

## Tools

- Splunk SPL
- Microsoft Sentinel KQL

Note: These are sample detection rules created for a simulated SOC lab.
