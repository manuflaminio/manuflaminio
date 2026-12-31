![Emanuele · Laboratorio Blue Team](assets/lab.svg)

[English profile](README.md) · [Indagini](#indagini-simulate) · [Laboratori](#esercitazioni-pratiche) · [Formazione](#formazione)

# Emanuele · Aspirante SOC Analyst

Cerco un **tirocinio come SOC Analyst a Napoli o da remoto**. Studio cybersecurity presso l’Istituto Elvetico. Nel mio laboratorio uso Wazuh per ricostruire gli eventi attorno a un alert e Wireshark per esaminare il traffico di rete.

## Indagini simulate

### Tre alert durante un aggiornamento. Quale chiudere?

**Solo uno dei tre alert corrisponde al ticket.** Sul server autorizzato compare una versione inattesa del file. Su un secondo server compare la versione corretta, ma manca l’autorizzazione per quel server.

[Leggi la decisione di triage e il passaggio di consegne](reports/03-file-integrity.it.md) · [Esamina i sette eventi](reports/03-events.csv)

Gli altri due casi simulati sono disponibili in inglese.

- [Accessi Windows](reports/01-windows.md) — Due tentativi falliti e un accesso riuscito provengono dallo stesso dispositivo?
- [Phishing](reports/02-phishing.md) — Quali verifiche restano da fare quando nei log del proxy non compare il dominio sospetto?

## Esercitazioni pratiche

Uso Wazuh su una macchina virtuale Ubuntu in VirtualBox, con un agent Linux. Le guide sono in inglese.

| Area | Obiettivo |
| --- | --- |
| [Wazuh](labs/wazuh/README.md) | Ricostruire una sequenza di eventi con DQL |
| [Windows](labs/windows/README.md) | Correlare gli eventi 4624 e 4625 |
| [Wireshark](labs/wireshark/README.md) | Collegare una risposta DNS a una connessione TCP |
| [Linux](labs/hardening/README.md) | Valutare quali servizi devono accettare connessioni remote |
| [Digital forensics](labs/forensics/README.md) | Verificare l’integrità di una copia di lavoro con SHA-256 |

## Formazione

Il mio percorso di studio comprende EHE, PEKIT Security e CompTIA Security+. BTL1 è un’area di interesse per il futuro. Le certificazioni elencate sono traguardi di studio.

[Discussioni pubbliche sui laboratori](https://github.com/manuflaminio/manuflaminio/issues)
