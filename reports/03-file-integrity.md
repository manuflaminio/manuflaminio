# SOC 03 · Three file changes during one maintenance window

[Leggi in italiano](03-file-integrity.it.md) · [Portfolio](../README.md)

**Simulated exercise** · Wazuh file integrity monitoring (FIM) · All times UTC on one fictional day

A deployment is in progress. The queue contains three alerts for the same path. Which can be closed against the change ticket?

### Approved change

| Ticket | Window | Host | File | Approved release |
| --- | --- | --- | --- | --- |
| CHG-42 | 10:00–10:15 | web-01 only | `/srv/www/index.html` | v17 → v18 |

[Inspect the seven events in GitHub’s CSV viewer](03-events.csv). These are synthetic, normalized records. Version labels stand in for file fingerprints matched to a release manifest. They are not native Wazuh fields.

### Your task

Filter the rows to `Wazuh-FIM`. For each alert, compare the host, time, path and version with CHG-42. Then check the other rows for independent evidence. Decide which alert deserves attention first.

<details>
<summary><strong>Reveal the analyst’s decision and evidence</strong></summary>

| Alert | Decision | Evidence |
| --- | --- | --- |
| E05 · 10:04:30 | Escalate first | The approved host now holds a file version outside the ticket. E06 confirms v19 was still on disk at 10:06. |
| E04 · 10:03:00 | Investigate scope | E07 confirms the expected version on an unapproved host. Check for a separate ticket or an overly broad deployment. |
| E03 · 10:02:13 | Accounted for | E01 gives the baseline and E02 records the approved deployment three seconds before the alert. Link E03 to CHG-42 while keeping E05 open. |

**Result:** One of three alerts matches the ticket. Filtering only by time and path would have suppressed both exceptions.

### Shift handoff

At 10:06 UTC, web-01 held v19 instead of the approved v18. Preserve the file, metadata and deployment logs. Ask the release owner to identify the process that wrote v19 and check the artifact against the trusted manifest. Confirm whether web-02 was an intended target. The records do not identify the writer or prove malicious intent.

**Closure criteria:** Document authorization for each host and version, or verify restoration to a known approved state and investigate the cause of the unexpected changes.

</details>

[Wazuh lab](../labs/wazuh/README.md) · [Evidence integrity](../labs/forensics/README.md) · [Portfolio](../README.md)
