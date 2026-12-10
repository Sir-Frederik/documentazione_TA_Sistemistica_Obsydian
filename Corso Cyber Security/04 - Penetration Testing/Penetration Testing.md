---
tags:
  - pentest
fonte: YouTube
---

## 🎯 Cos'è il penetration testing

> [!note] Definizione
> Il **penetration testing** (o *pentest*) è l'attività **autorizzata** di attaccare una rete o un sistema bersaglio per identificarne le **vulnerabilità** e i punti di accesso, così da poter indicare le azioni correttive (*remediation*) che metteranno la rete in sicurezza.

La parola chiave è **autorizzato**: senza il permesso del cliente non è un pentest, è un reato. ⚖️

## 🔦 Tipologie in base alle informazioni disponibili

In base a quante informazioni il ==**pentester**== ha sull'infrastruttura del cliente, il pentest può essere di 3 tipi:

- **Black Box**: il pentester ha pochissime informazioni o nessuna, proprio come un attaccante reale.
- **Gray Box**: il pentester ha informazioni **parziali**, ad esempio le credenziali di un utente normale o una parte della documentazione.
- **White Box**: il pentester ha moltissime informazioni (schemi di rete, codice sorgente, credenziali).

## 📍 Tipologie in base alla posizione

### Internal pentest

Il pentester si trova **all'interno** della rete del cliente, come se fosse un dipendente o un attaccante già entrato, e quindi ha di solito una visibilità più ampia.

### External pentest

Il pentest viene eseguito da una posizione **esterna** alla rete del cliente, come farebbe un attaccante da Internet: ==si interagisce solo con ciò che il cliente **espone all'esterno** (siti web, servizi pubblici, VPN), senza alcun accesso alla rete interna.==

==La posizione (interno/esterno) e il livello di informazioni (black/gray/white box) sono due aspetti **indipendenti**: un external pentest è spesso black box, ma può anche essere gray o white box, se il cliente fornisce informazioni.==

La rete ha quasi sempre ==maggiori protezioni verso l'esterno== che verso l'interno, quindi è ==meno probabile== riuscire a entrare sfruttando una **vulnerabilità nota** durante la fase di [[3) Exploitation|exploitation]].

Per questo bisogna concentrarsi **anche** su:

- la ricerca di informazioni con tecniche di [[OSINT]];
- l'**analisi dei portali web**;
- l'**analisi delle applicazioni web**.

## 🧭 Le fasi

#### Processo
[[1) Scansione]] ↠ [[2) Enumerazione]] ↠ [[3) Exploitation]] ↠ [[4) Privilege Escalation]]

Vedi anche la differenza con il [[Vulnerability Assessment]].
