# Emanuele · Portfolio Blue Team

[English profile](README.md) · [Attività su GitHub](https://github.com/manuflaminio/manuflaminio/pulse)

Studio cybersecurity presso l’Istituto Elvetico e cerco un **tirocinio come SOC Analyst a Napoli o da remoto**. Nel mio laboratorio uso Wazuh su Ubuntu in VirtualBox, con un agent Linux. Uso DQL per ricostruire gli eventi che precedono e seguono un alert.

## Come valuto un alert

Durante un aggiornamento autorizzato arrivano tre avvisi di modifica sullo stesso percorso. Per capire quali richiedono un’indagine, confronto ogni evento con la finestra di manutenzione, il server autorizzato e la versione prevista.

[Esamina i sette eventi](reports/03-events.csv) · [Apri il caso e il ragionamento](reports/03-file-integrity.md)

## Indagini simulate

I dati sono fittizi. Le schede tecniche sono in inglese.

- [Accessi Windows](reports/01-windows.md) — Due tentativi falliti e un accesso riuscito provengono dallo stesso dispositivo?
- [Phishing](reports/02-phishing.md) — Quali verifiche restano da fare quando il proxy non registra clic sul link sospetto?

## Esercitazioni pratiche

| Area | Obiettivo |
| --- | --- |
| [Wazuh](labs/wazuh/README.md) | Ricostruire una sequenza di eventi con DQL |
| [Windows](labs/windows/README.md) | Correlare gli eventi 4624 e 4625 |
| [Wireshark](labs/wireshark/README.md) | Collegare una risposta DNS a una connessione TCP |
| [Linux](labs/hardening/README.md) | Valutare quali servizi devono accettare connessioni remote |
| [Digital forensics](labs/forensics/README.md) | Verificare l’integrità di una copia di lavoro con SHA-256 |

## Formazione

Il mio percorso di studio comprende EHE, PEKIT Security, CompTIA Security+ e Cisco CCNA. BTL1 e CySA+ sono obiettivi futuri. Le certificazioni elencate sono traguardi di studio.

[Discussioni pubbliche sui laboratori](https://github.com/manuflaminio/manuflaminio/issues)
