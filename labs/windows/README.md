# Windows | Failed sign-ins followed by a success

**Simulated case** · All records below are fictional. Times are UTC on the same day. The destination is LAB-PC.

| Time | Event ID | Account | Source | Logon type |
| --- | --- | --- | --- | --- |
| 09:11:10 | 4625 | lab-user | 192.0.2.10 | 3 |
| 09:11:19 | 4625 | lab-user | 192.0.2.10 | 3 |
| 09:11:35 | 4624 | lab-user | 192.0.2.25 | 3 |

**Question** — Did the host behind the failed attempts successfully authenticate?

<details><summary>Review the evidence</summary>

4625 records a failed sign-in and 4624 a successful one. Type 3 indicates a network logon. The account matches, but the successful event has a different source address. These records alone do not establish that the same host succeeded.

Check which devices held those addresses at that time, inspect the failure status codes and verify whether the successful connection was expected. Look for later activity associated with the successful logon ID on LAB-PC.

</details>

[Back to profile](../../README.md)