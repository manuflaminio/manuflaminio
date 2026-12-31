# SOC 02 · A payroll email asks for a sign-in

**Simulated phishing investigation** · Initial priority: medium · Disposition: suspected phishing

A fictional employee reports an unexpected payroll message. All domains are reserved examples. No attachment or live URL is included.

## Evidence and timeline

| UTC | Source | Observation |
| --- | --- | --- |
| 10:02 | Mail gateway | One message delivered to the reporting mailbox |
| 10:06 | User report | Employee reports an urgent request to verify payroll details |
| 10:12 | Proxy search | No matching request from the managed laptop between 10:02 and 10:12 |

| Field | Training value |
| --- | --- |
| Display name | Payroll Support |
| From | payroll@company.example |
| Reply-To | help@external.example |
| Link host, defanged | payroll-check[.]example |
| Gateway authentication results | SPF fail, DKIM none, DMARC fail |

## Threat intelligence assessment

The sender authentication failure, unrelated reply address and unexpected sign-in request justify treating the message as suspicious. Forwarding can affect authentication, so check the trusted gateway headers and confirm the request with payroll through a known channel.

**ATT&CK hypothesis:** [T1566.002 · Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/). The link host is a fictional search indicator. It should never enter a production blocklist.

## Incident response

1. Preserve the message with headers and record its message ID. Search the gateway for the same link host and subject across recipients.
2. Quarantine matching copies after confirming scope. Ask whether the recipient used a phone or another device outside proxy coverage.
3. If credentials were submitted, escalate immediately for session revocation, credential reset and review of sign-ins and mailbox rules.
4. Record affected recipients, actions taken and remaining uncertainty. A clean proxy search on one laptop cannot exclude interaction elsewhere.

[Portfolio](../README.md)