# SOC 01 · Did the failed logons lead to access?

**Simulated Windows case** · Initial priority: low · Disposition: pending verification

Two failed network logons and one successful logon involved the same account on LAB-PC. The successful logon came from a different recorded IP address. The three events alone do not establish compromise.

## Timeline

[Source exercise](../labs/windows/README.md) · All times UTC · Account `lab-user` · Logon type 3

| Time | Event | Source | Observation |
| --- | --- | --- | --- |
| 09:11:10 | 4625 | 192.0.2.10 | First failure |
| 09:11:19 | 4625 | 192.0.2.10 | Second failure, nine seconds later |
| 09:11:35 | 4624 | 192.0.2.25 | Success from another address |

## Decision log

- **Working explanation:** A device with stale credentials could keep retrying while the user connects from another device. Verify the failure status codes and device ownership.
- **Alternative:** An unexpected device may have used valid credentials. Compare DHCP leases, workstation names and asset inventory at the event times.
- **Evidence gap:** The extract lacks a logon ID. Retrieve it from the original 4624 event and check subsequent activity on LAB-PC. If file share auditing is enabled, look for related 5140 events.
- **ATT&CK:** Two failures alone are insufficient to classify this as brute force. No confirmed malicious indicators.

## Response

Preserve the original event records. Escalate if the account owner denies the successful session or access to sensitive shares is unexplained. In that case, follow the incident procedure for session revocation and account protection. Otherwise document the verified device mapping and address any stale credentials before closure.

[Portfolio](../README.md)