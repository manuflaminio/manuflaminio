![Emanuele — Blue Team home lab. Linux agent to Wazuh to DQL search.](https://raw.githubusercontent.com/manuflaminio/manuflaminio/main/assets/lab.svg)

![Wazuh](https://img.shields.io/badge/Wazuh-146CA4?style=flat-square&logo=wazuh&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-B73E13?style=flat-square&logo=ubuntu&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-17283D?style=flat-square&logo=linux&logoColor=white) ![Wireshark](https://img.shields.io/badge/Wireshark-145B86?style=flat-square&logo=wireshark&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-26526B?style=flat-square&logo=virtualbox&logoColor=white)

I'm studying cybersecurity at Istituto Elvetico and looking for a **SOC Analyst internship**. I use my home lab to practice investigating alerts, reading logs and explaining what the evidence supports.

## Explore the labs

I run **Wazuh on Ubuntu in VirtualBox** with a Linux endpoint connected through a Wazuh agent. I use DQL to filter events and review activity around an alert.

| Lab | Investigation question | Format |
| --- | --- | --- |
| [Wazuh · Alert triage](https://github.com/manuflaminio/manuflaminio/tree/main/labs/wazuh) | What happened on the endpoint before and after the alert? | Walkthrough |
| [Windows · Events 4624 and 4625](https://github.com/manuflaminio/manuflaminio/tree/main/labs/windows) | Did the same host fail twice and then sign in? | Simulated case |
| [Wireshark · DNS and TCP](https://github.com/manuflaminio/manuflaminio/tree/main/labs/wireshark) | Can I trace a DNS answer to a completed TCP handshake? | Capture exercise |

## Current studies

- **Security operations** — alert triage, incident reporting and security fundamentals
- **Networking** — TCP/IP, DNS, DHCP and routing
- **Web security** — OWASP Top 10 exercises in local training environments
