---
tags:
  - fondamenti
  - cia
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## 🔒 Cos'è la riservatezza

> [!note] Definizione
> La **riservatezza** (*Confidentiality*) è la protezione dei dati da **accessi o divulgazioni non autorizzati**: solo le persone o i sistemi autorizzati sono effettivamente in grado di vedere un dato.

È il primo pilastro della [[Triade CIA]] (in italiano RID). Lo scopo è semplice: le informazioni non devono finire nelle mani sbagliate.

La riservatezza è importante perché:

- protegge la **privacy** delle persone;
- permette di mantenere un **vantaggio competitivo** per il business;
- serve a rispettare **leggi e normative**, come il **GDPR**.

##  Cinque metodi per garantire la riservatezza

### 🔐 Crittografia

Trasforma il **testo in chiaro** in un **testo cifrato** illeggibile, usando un algoritmo matematico e una **chiave**. È lo strumento più importante per garantire la riservatezza, sia per i **dati archiviati** (file, dischi, database) sia per i **dati in transito** (ad esempio con HTTPS).

### 🚪 Controllo degli accessi

Sono le regole e i meccanismi che stabiliscono **chi può vedere i dati**. Si applicano tramite nomi utente, password,  [[Autenticazione#🔢 Numero di fattori|autenticazione a due fattori]] (A2F) ed elenchi di autorizzazioni.

### 🎭 Data masking

Sostituisce i dati sensibili con caratteri dello stesso formato, che però **non rivelano nulla** del dato originale. Ad esempio i pallini al posto della password mentre la digiti, oppure la banca che mostra solo le ultime cifre dell'IBAN (`IT** **** **** 1234`).

### 🏢 Sicurezza fisica

Protegge gli oggetti **tangibili** che contengono o mostrano i dati: lettori di badge, armadietti e porte chiuse a chiave, ma anche i **filtri privacy** per lo schermo del PC.

> [!info] Cos'è un filtro privacy per lo schermo
> È una pellicola (o un pannello) da applicare sullo schermo, fatta di **micro-lamelle** simili a minuscole veneziane. Chi sta davanti allo schermo lo vede normalmente, mentre chi guarda di lato vede solo un'immagine scura. Serve contro lo ***shoulder surfing***, cioè sbirciare da sopra la spalla di qualcuno, tipico in treno, in aereo o negli open space. Il vicino curioso vede solo nero. 🕶️
> Alcuni portatili hanno questa funzione già integrata nello schermo, attivabile con un tasto.

### 🎓 Formazione e sensibilizzazione

Le persone sono l'**anello più debole** della maggior parte dei programmi di sicurezza, e quindi anche della riservatezza: phishing, password troppo semplici, file inviati al destinatario sbagliato. Per questo servono **formazione** e **sensibilizzazione** (vedi [[Security Awareness]] e [[Ingegneria sociale]]).

---

## APPUNTI

