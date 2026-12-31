# Hi, I'm Emanuele

I'm studying cybersecurity at Istituto Elvetico and looking for a **SOC Analyst internship**. I use my home lab to practice investigating alerts, reading logs and explaining what the evidence supports.

## Blue Team home lab

I run **Wazuh on Ubuntu in VirtualBox** with a Linux endpoint connected through a Wazuh agent. I use DQL to filter events and review the activity around an alert.

| Area | What I practice |
| --- | --- |
| Alert triage | Identify the affected host, check the alert rule and build a timeline from related events. |
| Windows security logs | Compare failed sign-ins (4625) with successful sign-ins (4624) by account, source and logon type. |
| Network analysis | Follow DNS queries and TCP handshakes in Wireshark to troubleshoot connectivity. |
| Linux administration | Inspect file permissions, network interfaces and routing tables from the command line. |

## A question I investigate

**Does a successful sign-in after several failures mean an account was compromised?**

I start by checking whether the events involve the same account, host and source address. Then I compare logon types and look for unusual activity after the successful sign-in. I document what I can confirm, possible explanations and what I would check next.

## Current studies

- **Security operations** — alert triage, incident reporting and security fundamentals
- **Networking** — TCP/IP, DNS, DHCP and routing
- **Web security** — OWASP Top 10 exercises in local training environments
