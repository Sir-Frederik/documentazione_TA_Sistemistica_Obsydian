---
tags:
  - fondamenti
  - cia
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## 🟢 Cos'è la disponibilità

> [!note] Definizione
> La **disponibilità** (*Availability*) garantisce che i dati e i sistemi siano **accessibili e utilizzabili correttamente** quando servono, da parte di chi ne ha diritto.

È il terzo pilastro della [[Triade CIA]].

Se gli utenti non riescono ad accedere ai dati, la sicurezza ha **già fallito**: dati perfettamente riservati e integri, ma irraggiungibili, non servono a nessuno.

> [!important] Ricorda
> La disponibilità è un **requisito fondamentale** per l'azienda.

## 🔢 Misurare la disponibilità: la regola dei "9"

La disponibilità si misura spesso in **percentuale di tempo** in cui un sistema è operativo (*uptime*), e si parla di "numero di 9":

- **tre 9** (99,9%): circa **8,76 ore** di inattività all'anno;
- **quattro 9** (99,99%): circa **52,6 minuti** all'anno;
- **cinque 9** (99,999%): ==appena **5,26 minuti** di inattività all'anno. Il 99,999% è la percentuale di **disponibilità**, non di mancata disponibilità.==

Più "9" prometti, più ti servono **ridondanza** e una **progettazione** accurata per raggiungere quel livello. Di solito questi valori vengono fissati per contratto negli **SLA** (*Service Level Agreement*) tra fornitore e cliente. E in genere ogni 9 in più si porta dietro anche uno 0 in più nel budget. 💸

## ❓ Perché è importante

L'**alta disponibilità** è importante per tre motivi:

1. garantire la **continuità operativa** del business;
2. mantenere la **fiducia dei clienti**;
3. proteggere la **reputazione aziendale**.

## 🔁 Ridondanza

È la strategia **più importante** in assoluto per garantire la disponibilità. Consiste nell'avere **componenti duplicati**, pronti a subentrare se quello principale smette di funzionare. Un po' come i tanti cavi che sostengono la cabina di un ascensore: se se ne rompe uno, gli altri tengono. 🛗

Ci sono **4 tipi di ridondanza** da integrare nei sistemi:

1. dei **server**;
2. dei **dati**;
3. della **rete**;
4. dell'**alimentazione**.

### 🖥️ Ridondanza dei server

Prevede l'uso di **più server** dietro a un **bilanciatore di carico** (*load balancer*), che distribuisce le richieste tra di loro, insieme a meccanismi di **failover**: se un server si guasta, il traffico passa automaticamente agli altri.

Le piattaforme cloud come **AWS** e **Azure** semplificano molto questo lavoro, grazie ai **gruppi di autoscaling** (che aggiungono o tolgono server in base al carico) e alle **zone di disponibilità** (data center separati fisicamente, così che un guasto in uno non blocchi tutto).

> [!question] Kubernetes è un bilanciatore di carico?
> Non esattamente, ma ci va vicino. **Kubernetes** è un **orchestratore di container**: gestisce automaticamente molte copie (*repliche*) della stessa applicazione su più server. Al suo interno ha anche funzioni di **bilanciamento del carico**, che distribuiscono le richieste tra le repliche, e di **auto-riparazione**: se un container o un nodo si guasta, ricrea le repliche altrove.
> Quindi Kubernetes è un ottimo esempio di **ridondanza dei server** in pratica, ma è molto più di un bilanciatore. I bilanciatori "puri" sono strumenti come **HAProxy**, **NGINX** o i load balancer dei provider cloud, che spesso vengono messi proprio davanti al cluster Kubernetes.

### 💾 Ridondanza dei dati

Consiste nel **conservare copie dei dati in più luoghi**. Array **RAID** (più dischi combinati, così che la rottura di uno non faccia perdere i dati), **database replicati** e una combinazione di **backup in locale e in cloud** fanno sì che i dati restino accessibili anche se uno di questi sistemi si guasta.

Un ottimo riferimento è la ==regola di backup **3-2-1** (non 2-3-1): **3** copie dei dati, su **2** supporti diversi, di cui **1** fuori sede.==

![[Pasted image 20261201165253.png|343]]

> [!tip] La versione aggiornata: 3-2-1-1-0
> Con la diffusione dei ransomware, che cercano di cifrare anche i backup, oggi si parla spesso di regola **3-2-1-1-0**: alle tre regole classiche si aggiungono **1** copia **offline o immutabile** (che non può essere modificata né cancellata) e **0** errori nei test di ripristino. Un backup mai provato è solo una speranza salvata su disco. 🤞

### 🌐 Ridondanza della rete

Offre **più percorsi** lungo cui i dati possono viaggiare. Se la connessione principale si interrompe, il traffico viene deviato automaticamente su un collegamento secondario, spesso di un **provider diverso**.

### 🔌 Ridondanza dell'alimentazione

Si basa su fonti di alimentazione di riserva, come **gruppi di continuità** (*UPS*) e **generatori diesel**, che garantiscono il funzionamento dei sistemi in caso di blackout.

## 🧗 Tolleranza ai guasti e resilienza

Due concetti simili, ma diversi:

- **Tolleranza ai guasti** (*fault tolerance*): è la capacità di un sistema di **continuare a funzionare**, anche a capacità ridotta, quando si verifica un guasto.
- **Resilienza** (*resilience*): è la capacità di un sistema di **riprendersi rapidamente** da un'interruzione, che si tratti di un guasto hardware, di un attacco informatico o di una calamità.

In sintesi: la tolleranza ai guasti è non cadere, la resilienza è rialzarsi in fretta. 🥊

---

## APPUNTI

