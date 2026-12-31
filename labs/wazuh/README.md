# Wazuh | Triage an authentication alert

**Practice guide · Ubuntu VM and Linux agent**

Can I reconstruct what happened on one endpoint from its alerts?

1. In the Wazuh dashboard, select the alerts index and a time window containing an authentication alert. Record the time zone.
2. Open the alert and copy its agent name and rule ID. Replace the examples in this DQL filter with those values.

```text
agent.name: "lab-linux" AND rule.id: "5710"
```

3. Remove the rule filter and review the same agent five minutes before and after the alert. Sort oldest first.
4. Compare the source address, account and service where available. Check the endpoint authentication log for activity that did not generate alerts.

## Case notes

| UTC time | Source | Evidence | Interpretation |
| --- | --- | --- | --- |
| … | … | … | … |

Record the most likely explanation, one alternative and the evidence needed to decide. Redact personal data and secrets before sharing.

[Back to profile](../../README.md)