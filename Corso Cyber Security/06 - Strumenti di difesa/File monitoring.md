---
tags:
  - difesa
corso: SOC Analyst Junior
fonte: Udemy
---

## 📂 Cos'è il file monitoring

> [!note] Definizione
> Il **file monitoring** (spesso chiamato **FIM**, *File Integrity Monitoring*) è il monitoraggio dei **file** di un sistema, per accorgersi di qualsiasi accesso o modifica sospetta. Fa parte dei [[Device e software di protezione]].

Controlla:

- l'**integrità** e la **disponibilità** dei file;
- la **riservatezza** dei file, cioè eventuali **accessi non autorizzati**;
- la **sicurezza delle informazioni e dei dati**, ad esempio tentativi di **esfiltrazione**;
- le **modifiche non autorizzate**;
- le **attività sospette**, come quelle tipiche dei **ransomware**.

> [!info] Cos'è l'esfiltrazione dei dati
> L'**esfiltrazione** (*data exfiltration*) è il **trasferimento non autorizzato di dati** dall'interno di un'organizzazione verso l'esterno, ad esempio verso un server controllato dall'attaccante. In pratica è il furto vero e proprio dei dati: l'attaccante non si limita a guardarli, se li porta via.

> [!warning] Cos'è un ransomware
> Il **ransomware** è un tipo di malware che **cifra i file** della vittima rendendoli inutilizzabili, e poi chiede un **riscatto** (*ransom*) per fornire la chiave di decifratura. Oggi spesso si parla di **doppia estorsione**: prima di cifrare i file, gli attaccanti li esfiltrano e minacciano di pubblicarli se il riscatto non viene pagato. 💰🔒

## ⚙️ Come funziona

Il file monitoring lavora sulla base di **regole prestabilite e modificabili**, che stabiliscono tre cose.

**Cosa monitorare.** Non si controllano tutti i file del sistema, ma quelli importanti: file di sistema e di configurazione, cartelle con dati sensibili, eseguibili. Su questi file il sistema crea una **baseline**, cioè una "fotografia" dello stato iniziale, calcolando per ognuno un **hash** (una sorta di impronta digitale del contenuto). Se il file cambia anche di un solo carattere, l'hash cambia.

**Quali eventi considerare.** Le regole definiscono quali azioni registrare: creazione, modifica, cancellazione, rinomina, cambio dei permessi o semplice accesso a un file.

**Cosa è lecito e cosa no.** Qui entrano in gioco **whitelist** e **blacklist**. Ad esempio, un aggiornamento di sistema che modifica dei file di sistema durante la finestra di manutenzione è un'attività **attesa** (whitelist), mentre lo stesso tipo di modifica fatta alle 3 di notte da un processo sconosciuto non lo è. Allo stesso modo si può stabilire che una cartella riservata sia accessibile solo a certi utenti, e segnalare ogni accesso da parte di altri.

Quando un evento viola le regole, il file monitoring genera un **allarme**, che in genere viene inviato al [[SIEM - Security Information and Event Management|SIEM]]. Molti [[IPS-IDS|HIDS]] includono questa funzione: ad esempio **Wazuh**, **OSSEC**, **Tripwire** o **AIDE**.

## 🚨 Il segnale tipico del ransomware

Se vengono modificate le **estensioni** dei file, c'è un'alta probabilità che si tratti di un'attività **ransomware**. Il ransomware infatti, mentre cifra i file, spesso li rinomina aggiungendo un'estensione tutta sua (ad esempio `documento.docx` che diventa `documento.docx.locked`).

Il campanello d'allarme vero, però, non è un singolo file rinominato, ma una **raffica** di rinomine e modifiche su tantissimi file in pochissimo tempo. Nessun utente rinomina mille file al minuto, a meno che non sia molto, molto arrabbiato. 😤

---

## APPUNTI

