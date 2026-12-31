# SOC 03 · Tre alert durante un aggiornamento

[Portfolio italiano](../README.it.md) · [English report](03-file-integrity.md) · [Sette eventi in CSV](03-events.csv)

**Simulazione di monitoraggio dell’integrità dei file con Wazuh.** Il ticket `CHG-42` autorizza il passaggio da v17 a v18 per `/srv/www/index.html` su **web-01**, dalle 10:00 alle 10:15 UTC.

Tutti e tre gli alert riguardano il file indicato e ricadono nell’orario previsto. Se li chiudessi in base a questi due criteri, perderei due anomalie.

## Decisioni in ordine di priorità

| Alert · UTC | Riscontro | Decisione |
| --- | --- | --- |
| E05 · 10:04:30 | Su web-01 compare **v19**. E06 conferma che alle 10:06 il file è ancora alla versione inattesa. | Segnalare subito la modifica al responsabile del rilascio e preservare le evidenze. |
| E04 · 10:03:00 | E07 conferma v18 su **web-02**, un server escluso dal ticket. | Cercare un secondo ticket e verificare quali server erano inclusi nella distribuzione. |
| E03 · 10:02:13 | E01 mostra v17 su web-01. E02 registra il rilascio autorizzato di v18 tre secondi prima di E03. | Associare E03 al ticket e chiudere solo questo alert. |

## Percorso di verifica

```mermaid
flowchart TD
    A["Tre alert sul file nella finestra prevista"] --> B{"Server autorizzato?"}
    B -->|No| C["E04 · Verificare web-02"]
    B -->|Sì| D{"Versione approvata?"}
    D -->|No| E["E05 · Indagare su v19"]
    D -->|Sì| F["E03 · Rilascio confermato da E02"]
```

## Consegna al turno successivo

**Priorità a web-01.** Conservare una copia di v19 con hash, metadati e log del rilascio. Confrontare l’hash con il registro delle versioni approvate. Cercare nei log di audit, se disponibili, il processo e l’account che hanno scritto il file intorno alle 10:04:30 UTC.

**In parallelo, verificare web-02.** Chiedere al responsabile del rilascio se esiste un’autorizzazione separata. In caso contrario, verificare la configurazione della distribuzione e l’eventuale coinvolgimento di altri server.

I dati non identificano l’autore delle modifiche. Un errore di distribuzione resta plausibile. Per chiudere il caso occorre documentare l’autorizzazione o verificare il ripristino dello stato approvato e chiarire la causa delle eccezioni.

## Come ripetere l’analisi

Nel [CSV](03-events.csv), seleziona le righe con `source = Wazuh-FIM`. Confronta orario, percorso, server e versione con CHG-42. Poi torna alle sette righe per verificare lo stato iniziale, il rilascio e le osservazioni successive.

I dati sono sintetici. Le sigle v17, v18 e v19 rappresentano versioni riconosciute tramite impronte dei file. Il CSV è una semplificazione didattica del caso.

[Laboratorio Wazuh](../labs/wazuh/README.md) · [Verifica dell’integrità con SHA-256](../labs/forensics/README.md)
