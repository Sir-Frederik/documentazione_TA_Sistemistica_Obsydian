---
tags:
  - cybersecurity
  - SOC
  - corso-soc-junior
  - udemy
  - analista-soc
corso: SOC Analyst Junior
fonte: Udemy
---

## 👥 I livelli dell'analista SOC

L'analista SOC ha gli stessi ruoli e le stesse competenze del SOC nel suo complesso: monitoraggio, triage, risposta agli incidenti e così via (vedi gli [[SOC - Security Operations Center#🎯 Obiettivi del SOC|obiettivi del SOC]]).

Il ruolo dell'analista SOC è suddiviso in **3 livelli**:

- **Tier 1**
- **Tier 2**
- **Tier 3**

> [!question] Da cosa si differenziano?
> Si potrebbe pensare che la struttura del SOC sia **gerarchica**, ma in realtà nessun livello sta "sopra" l'altro: ognuno ha semplicemente **ruoli specifici**. Niente piramidi, solo specializzazioni. 🧩

## 1️⃣ Tier 1: monitoraggio e triage

Il primo livello si occupa del **monitoraggio** e del **triage** di log, eventi, anomalie e allarmi.

È il classico analista davanti alla console: deve prendere in carico tutti gli allarmi generati dal [[SIEM - Security Information and Event Management|SIEM]] o da altri software di monitoraggio e capire **in breve tempo**:

- quale tipo di incidente potenziale sta affrontando;
- perché l'allarme è stato generato;
- se si tratta di un **falso positivo**.

Le possibili strade sono due:

- se l'allarme è un **falso positivo**, il Tier 1 può **chiuderlo in autonomia**;
- se invece i sospetti sono concreti, lo **scala al secondo livello**.

> [!info] Fin dove arriva il Tier 1
> ==Il **primo livello** generalmente **non fornisce soluzioni né remediation**: il suo compito si ferma al monitoraggio e al triage.== Ogni SOC, comunque, può definire limiti diversi tramite procedure e processi interni.

## 2️⃣ Tier 2: analisi e risposta agli incidenti

Una volta ingaggiato, il secondo livello effettua **analisi e correlazioni più approfondite**. Il suo compito è **stabilire se un evento sia davvero un incidente**.

Se si tratta di un vero e proprio incidente, viene messa in atto la **risposta all'incidente**:

1. **Contenimento:** per mitigare i danni dell'incidente, dell'attacco o della compromissione.
2. **Remediation e mitigation:** se dati e conferme lo permettono, il Tier 2 fornisce ai **centri di competenza** le indicazioni per risolvere il problema.

> [!example] Esempio: brute force su RDP
> Un indirizzo IP sta tentando un attacco di **[[Attacco Brute Force|brute force]]** verso un servizio [[Protocollo RDP|RDP]]. Il Tier 2 conferma che l'attività è reale.
> Una possibile remediation è inoltrare la richiesta al [[NOC - Network operation Center]], affinché imposti una **regola sul firewall** per bloccare l'IP sorgente. Porta chiusa, attaccante fuori. 🚪

## 3️⃣ Tier 3: analisi avanzate

Il terzo livello è il **più avanzato** e si occupa solitamente di:

- [[Penetration Testing|Penetration Test]];
- [[Vulnerability Assessment]];
- **analisi forense**, quando prevista.

### Quando interviene il Tier 3

**Compromissione grave e sofisticata.** Poniamo che i livelli 1 e 2 rilevino segnali di una compromissione grave e sofisticata, che però si manifesta solo come **anomalie generiche** (ad esempio eventi sospetti in una particolare rete). Viene allora ingaggiato il Tier 3, che svolge ==un'**analisi approfondita** (indagine sull'incidente, *threat hunting*, analisi forense) per capire cosa stia accadendo e come gli attaccanti siano riusciti a entrare nella rete. Il penetration test, invece, si usa soprattutto in modo **preventivo**, per scoprire da dove un attaccante *potrebbe* entrare.==

Anche dopo un incidente, però, il Tier 3 può usare tecniche da penetration tester per **riprodurre il possibile vettore d'attacco**, così da confermare da dove sono passati gli attaccanti e se il varco è ancora aperto.

**Macchina con dati sensibili compromessa.** Se un malware compromette una macchina che contiene dati sensibili, il Tier 3 esegue l'**analisi forense** per capire quali dati siano stati trafugati ed esfiltrati verso l'esterno.

> [!info] Analisi forense
> L'**analisi forense** (*digital forensics*) consiste nel raccogliere, preservare e analizzare le prove digitali di un incidente, ricostruendo cosa è successo, quando e come.
> A differenza della normale analisi, ha anche uno **scopo legale**: le prove devono essere raccolte in modo da poter essere usate, se necessario, in sede giudiziaria. Qui si lavora come su una scena del crimine: guai a toccare qualcosa senza guanti. 🧤

---



