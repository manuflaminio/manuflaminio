![Emanuele — Blue Team home lab. Linux agent to Wazuh to DQL search.](https://raw.githubusercontent.com/manuflaminio/manuflaminio/main/assets/lab.svg)

![Wazuh](https://img.shields.io/badge/Wazuh-146CA4?style=flat-square&logo=wazuh&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-B73E13?style=flat-square&logo=ubuntu&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-17283D?style=flat-square&logo=linux&logoColor=white) ![Wireshark](https://img.shields.io/badge/Wireshark-145B86?style=flat-square&logo=wireshark&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-26526B?style=flat-square&logo=virtualbox&logoColor=white)

I'm studying cybersecurity at Istituto Elvetico and looking for a **SOC Analyst internship**. I use my home lab to practice investigating alerts, reading logs and explaining what the evidence supports.

[Investigation reports](#soc-investigation-reports) · [Home lab](#blue-team-home-lab) · [Training](#training-and-certification-goals) · [Activity and contact](#activity-and-contact)

## SOC investigation reports

Both cases use fictional evidence. Each report separates observations from hypotheses and explains when to escalate.

| Case | Triage decision |
| --- | --- |
| [01 · Windows sign-ins](https://github.com/manuflaminio/manuflaminio/blob/main/reports/01-windows.md) | Verify device ownership before linking two failures to a successful sign-in from another address. |
| [02 · Payroll phishing](https://github.com/manuflaminio/manuflaminio/blob/main/reports/02-phishing.md) | Investigate a suspicious link and check for interaction beyond the managed laptop. |

## Blue Team home lab

I run **Wazuh on Ubuntu in VirtualBox** with a Linux endpoint connected through a Wazuh agent. I use DQL to filter events and review activity around an alert.

| Lab | Investigation question | Format |
| --- | --- | --- |
| [Wazuh · Alert triage](https://github.com/manuflaminio/manuflaminio/tree/main/labs/wazuh) | What happened on the endpoint before and after the alert? | Walkthrough |
| [Windows · Events 4624 and 4625](https://github.com/manuflaminio/manuflaminio/tree/main/labs/windows) | Did the same host fail twice and then sign in? | Simulated case |
| [Wireshark · DNS and TCP](https://github.com/manuflaminio/manuflaminio/tree/main/labs/wireshark) | Can I trace a DNS answer to a completed TCP handshake? | Capture exercise |
| [Linux · System hardening](https://github.com/manuflaminio/manuflaminio/blob/main/labs/hardening/README.md) | Which services need to accept remote connections? | Review checklist |
| [Digital forensics · Evidence integrity](https://github.com/manuflaminio/manuflaminio/blob/main/labs/forensics/README.md) | How can I verify that a log export stayed unchanged? | SHA-256 exercise |

## Training and certification goals

My current study plan and future interests are listed below. All certifications are goals.

| Focus | Study path |
| --- | --- |
| Security fundamentals and risk | EC-Council EHE · PEKIT Security · CompTIA Security+ |
| Network security, routing and switching | Cisco CCNA |
| Future areas of interest | Blue Team Level 1 · CompTIA CySA+ |

## Activity and contact

![Last commit](https://img.shields.io/github/last-commit/manuflaminio/manuflaminio?style=flat-square&color=146CA4) ![Commits per month](https://img.shields.io/github/commit-activity/m/manuflaminio/manuflaminio?style=flat-square&color=116962)

[Repository activity](https://github.com/manuflaminio/manuflaminio/pulse) · [Commit history](https://github.com/manuflaminio/manuflaminio/commits/main/) · [Contribution graph](https://github.com/manuflaminio)

I'm open to **SOC internships in Naples or remote**. For public questions about the labs, [open a GitHub issue](https://github.com/manuflaminio/manuflaminio/issues/new). Please leave out private details and raw logs.
