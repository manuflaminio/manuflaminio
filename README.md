![Emanuele — Blue Team home lab. Linux agent to Wazuh to DQL search.](https://raw.githubusercontent.com/manuflaminio/manuflaminio/main/assets/lab.svg)

![Wazuh](https://img.shields.io/badge/Wazuh-146CA4?style=flat-square&logo=wazuh&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-B73E13?style=flat-square&logo=ubuntu&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-17283D?style=flat-square&logo=linux&logoColor=white) ![Wireshark](https://img.shields.io/badge/Wireshark-145B86?style=flat-square&logo=wireshark&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-26526B?style=flat-square&logo=virtualbox&logoColor=white)

**[Italiano 🇮🇹](https://github.com/manuflaminio/manuflaminio/blob/main/README.it.md)** · [Investigations](#investigations) · [Home lab](#home-lab) · [Training](#training) · [Activity](#activity)

I'm Emanuele, a cybersecurity student at Istituto Elvetico looking for a **SOC Analyst internship in Naples or remote**. In my home lab I use Wazuh and Wireshark to investigate alerts and document what still needs verification.

## Investigations

### Which file changes belong to the approved deployment?

Three Wazuh alerts arrive during a maintenance window. The ticket covers one server and one release. Compare seven events against the ticket, then open the decision table to check your reasoning.

**[Review the events ↗](https://github.com/manuflaminio/manuflaminio/blob/main/reports/03-events.csv)** · **[Open the case and solution ↗](https://github.com/manuflaminio/manuflaminio/blob/main/reports/03-file-integrity.md)**

All three investigations use simulated evidence.

| More cases | Key decision |
| --- | --- |
| [Windows sign-ins](https://github.com/manuflaminio/manuflaminio/blob/main/reports/01-windows.md) | Check device ownership before linking failed logons to a successful one. |
| [Payroll phishing](https://github.com/manuflaminio/manuflaminio/blob/main/reports/02-phishing.md) | Decide what to investigate when a proxy search returns no clicks. |

## Home lab

Wazuh runs on Ubuntu in VirtualBox and receives events from a Linux agent.

| Lab | Investigation question | Format |
| --- | --- | --- |
| [Wazuh · Alert triage](https://github.com/manuflaminio/manuflaminio/tree/main/labs/wazuh) | What happened on the endpoint before and after the alert? | Walkthrough |
| [Windows · Events 4624 and 4625](https://github.com/manuflaminio/manuflaminio/tree/main/labs/windows) | Did the same host fail twice and then sign in? | Simulated case |
| [Wireshark · DNS and TCP](https://github.com/manuflaminio/manuflaminio/tree/main/labs/wireshark) | Can I trace a DNS answer to a completed TCP handshake? | Capture exercise |
| [Linux · System hardening](https://github.com/manuflaminio/manuflaminio/blob/main/labs/hardening/README.md) | Which services need to accept remote connections? | Review checklist |
| [Digital forensics · Evidence integrity](https://github.com/manuflaminio/manuflaminio/blob/main/labs/forensics/README.md) | How can I verify that a log export stayed unchanged? | SHA-256 exercise |

## Training

My current study plan and future interests are listed below. All certifications are goals.

| Focus | Study path |
| --- | --- |
| Security fundamentals and risk | EC-Council EHE · PEKIT Security · CompTIA Security+ |
| Network security, routing and switching | Cisco CCNA |
| Future areas of interest | Blue Team Level 1 · CompTIA CySA+ |

## Activity

![Last commit](https://img.shields.io/github/last-commit/manuflaminio/manuflaminio?style=flat-square&color=146CA4) ![Commits per month](https://img.shields.io/github/commit-activity/m/manuflaminio/manuflaminio?style=flat-square&color=116962)

[Repository activity](https://github.com/manuflaminio/manuflaminio/pulse) · [Commit history](https://github.com/manuflaminio/manuflaminio/commits/main/)

[Ask a public question about a lab](https://github.com/manuflaminio/manuflaminio/issues/new). Please leave out private details and raw logs.
