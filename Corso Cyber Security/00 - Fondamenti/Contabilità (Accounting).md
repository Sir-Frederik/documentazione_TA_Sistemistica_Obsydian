---
tags:
  - fondamenti
  - aaa
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## 📒 Cos'è la contabilità (accounting)

> [!note] Definizione
> La **contabilità** (*accounting*), nei sistemi informatici, è il processo di **monitoraggio, registrazione e tracciamento** delle attività degli utenti, così che esista sempre una **traccia verificabile** di cosa è stato fatto, quando e da chi.

È la terza "A" del [[Modello AAA]]. Le registrazioni raccolte servono per controlli, indagini e per il [[Non ripudio|non ripudio]].

Pensa all'estratto conto della banca: se riportasse solo una lista di importi, non ti fideresti granché. Se invece per ogni transazione ci sono data, importo ed esercente, lo trovi molto più affidabile. I dati tracciati danno **ordine, controllo e tranquillità**.

Nelle reti e nei sistemi aziendali, ovviamente, la contabilità non registra solo il denaro, ma ogni attività rilevante: accessi e disconnessioni, accessi ai file, modifiche, installazioni di software, **escalation dei privilegi**, tentativi di accesso falliti, ~~quante volte sei andato al bagno~~ e violazioni delle policy.

> [!question]- Cos'è l'escalation dei privilegi?
> È quando un utente (o un attaccante) riesce a ottenere **più permessi di quelli che dovrebbe avere**: ad esempio passa da utente normale ad amministratore. Può essere legittima, come quando un tecnico usa temporaneamente i permessi di admin per installare un programma, oppure malevola, quando un attaccante sfrutta una vulnerabilità per prendersi il controllo della macchina. È esattamente la fase che hai già studiato nel pentest: [[4) Privilege Escalation]]. Ecco perché va sempre registrata. 👑

## 🏆 I 5 risultati principali della contabilità

Un buon programma di contabilità permette di ottenere:

1. una **traccia di audit**;
2. la **conformità normativa**;
3. la possibilità di fare **analisi forensi** 🔬;
4. l'**ottimizzazione delle risorse**;
5. la **responsabilità degli utenti**.

### 🧾 Traccia di audit

È una **registrazione cronologica a prova di manomissione** di ogni evento che avviene in un sistema. È ciò che i **revisori** esaminano per verificare che i controlli funzionino, ed è ciò che gli **investigatori** consultano in caso di incidente. È anche la base del [[Non ripudio#📜 Traccia di audit sicura|non ripudio]].

Una buona traccia di audit deve avere:

1. **data e ora** di ogni evento;
2. l'**utente** specifico (va bene anche un ID univoco);
3. una **protezione dalle modifiche**.

Per garantire il terzo punto, spesso i log vengono salvati in una **posizione di archiviazione separata**, così che chi agisce sul sistema non possa anche ritoccarne i registri.

> [!info] Audit, traccia di audit, registro: facciamo ordine
> - Il **registro** (o *log*) è l'elenco delle singole voci: "alle 10:15 l'utente X ha aperto il file Y".
> - La **traccia di audit** (*audit trail*) è l'insieme ordinato di queste registrazioni, che permette di ricostruire passo per passo chi ha fatto cosa e quando. In pratica è un registro pensato apposta per i controlli.
> - L'**audit** (*verifica*) è l'**attività** di esaminare quella traccia, per controllare che tutto sia regolare.
>
> "Sicura" vuol dire che nessuno, nemmeno un amministratore, può modificare o cancellare le voci senza che si noti: ad esempio perché vengono salvate su supporti non modificabili, protette con hash concatenati o inviate subito a un sistema esterno come il [[SIEM - Security Information and Event Management|SIEM]]. Insomma: il registro è il diario, la traccia di audit è il diario tenuto in modo che nessuno possa strappare le pagine, e l'audit è la lettura del diario. 📔

### ⚖️ Conformità normativa

Normative come **HIPAA** (sanità, USA), **PCI DSS** (pagamenti con carta), **Sarbanes-Oxley** (bilanci delle società quotate, USA), **GDPR** (dati personali, UE) e le regole della **SEC** sulla trasparenza in materia di cybersecurity impongono alle organizzazioni di conservare **registri dettagliati** delle attività. Senza una contabilità solida non è possibile dimostrare la conformità, né superare un audit.

Spesso queste normative impongono anche di **comunicare gli incidenti** entro tempi molto stretti. In Europa le regole principali sono:

- **NIS2**: per i soggetti che rientrano nella direttiva, un **preallarme entro 24 ore** dalla scoperta di un incidente significativo, una **notifica entro 72 ore** e una **relazione finale entro un mese**, da inviare al CSIRT nazionale (in Italia [[CERT-CSIRT|CSIRT Italia]]);
- **GDPR**: se l'incidente riguarda **dati personali**, va notificato al Garante Privacy **entro 72 ore**;
- **DORA**: per banche, assicurazioni e altri soggetti finanziari, la prima notifica degli incidenti informatici gravi va fatta **entro poche ore**.

In tutti i casi vale la stessa regola: senza log affidabili non sai nemmeno cosa comunicare, quindi i dati della contabilità devono essere **rapidi e affidabili**.  🕐🏃‍♂️‍➡️

> [!question]- E negli USA? 🔫
> Con le regole della **SEC** (l'autorità di vigilanza sui mercati finanziari americani), in vigore da **dicembre 2023**, le società quotate negli USA hanno **4 giorni lavorativi** per comunicare un incidente informatico rilevante. I 4 giorni partono dal momento in cui l'azienda stabilisce che l'incidente è rilevante, non dall'attacco.

### 🔬 Analisi forense

I registri forniscono agli investigatori le tracce da seguire, e sono fondamentali per stabilire:

1. il **punto iniziale** della compromissione;
2. **quali dati** sono stati consultati;
3. **per quanto tempo** l'attaccante è rimasto nel sistema;
4. se si è **spostato lateralmente** all'interno della rete (*movimento laterale*: passare da una macchina compromessa ad altre macchine della stessa rete, vedi [[Pivoting]]).

### 📊 Ottimizzazione delle risorse

I dati della contabilità mostrano **come vengono usate** risorse e sistemi, e permettono di correggere il tiro. Ad esempio, se il reparto marketing usa ogni mese il 100% dello spazio cloud assegnato e il reparto vendite solo il 30%, si può ridistribuire lo spazio senza spendere un euro in più. 💶

### 🙋 Responsabilità degli utenti

Quando gli utenti sanno che le loro azioni vengono registrate, si comportano con **più cautela**. Questo scoraggia gli abusi da parte di chi è già dentro l'azienda e favorisce il rispetto delle policy.

## 🧰 Strumenti comuni

![[Pasted image 20261210121222.png]]

### 🗄️ Server Syslog

Raccolgono i log provenienti da dispositivi di rete, server e applicazioni in un **archivio centrale**, dove possono essere consultati e analizzati in un unico posto. Usano il protocollo **Syslog**, di solito sulla [[Porte di rete|porta]] 514.

### 🦈 Analizzatori di rete

Gli analizzatori di rete come [[Wireshark 🦈|Wireshark]] e **Zeek** catturano l'attività **a livello di pacchetto**, mostrando esattamente cosa transita sulla rete.

### 💻 Strumenti EDR

Gli **EDR** (*Endpoint Detection and Response*, rilevamento e risposta sugli endpoint), come **CrowdStrike Falcon** e **SentinelOne**, registrano l'attività dei processi, le modifiche ai file e i comandi eseguiti su una singola workstation o un singolo server. Si possono vedere come l'evoluzione dell'antivirus: non si limitano a bloccare i file malevoli, ma registrano tutto quello che succede sulla macchina.

### 🧠 Piattaforme SIEM

Per mettere tutto in-SIEM-e si usano le piattaforme [[SIEM - Security Information and Event Management|SIEM]], come **Splunk**, **Microsoft Sentinel** ed **Elastic Security**. Correlano gli eventi provenienti da tutti i componenti dell'ambiente in un unico punto centralizzato, per analizzarli in tempo reale.

> [!info]- Elastic Security ed ELK sono la stessa cosa?
> Quasi. **ELK** è il nome storico dello stack di Elastic, formato da tre strumenti open source: **Elasticsearch** (archivia e cerca i dati), **Logstash** (raccoglie e trasforma i log) e **Kibana** (mostra i dati in dashboard). Oggi si chiama **Elastic Stack**, anche perché nel frattempo si sono aggiunti altri componenti.
> **Elastic Security** è la soluzione di sicurezza costruita **sopra** l'Elastic Stack: aggiunge regole di rilevamento, gestione degli allarmi e funzioni da SIEM. Quindi ELK è il motore, Elastic Security è l'auto completa. 🏎️
> [Per approfondire](obsidian://open?vault=TA%20-%20Sistemistica&file=Documentazione%20%F0%9F%93%96%2F%F0%9F%91%A5ELK%20STACK%20-%20Elastic%20Stack)

### 🤖 SOAR

Oggi la contabilità alimenta anche le piattaforme di orchestrazione, i [[SOAR - Security Orchestration Automation and Response|SOAR]]. Queste piattaforme ricevono i log dal SIEM ed eseguono in automatico le procedure di risposta predefinite, come **disabilitare un account compromesso** o **isolare un host infetto** (quarantena).

---

## APPUNTI

