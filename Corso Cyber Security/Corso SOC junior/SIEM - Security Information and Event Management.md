---
tags:
  - cybersecurity
  - SOC
  - SIEM
  - corso-soc-junior
  - udemy
corso: SOC Analyst Junior
fonte: Udemy
---

## 🧠 Cos'è il SIEM

> [!note] Definizione
> Il **SIEM** (*Security Information and Event Management*) è il principale strumento di un [[SOC - Security Operations Center|SOC]]: è un software che permette di **aggregare tutti i log** provenienti dai dispositivi che ne sono sorgente.

## ⚙️ Caratteristiche di un SIEM

Un SIEM si occupa di:

- **raccogliere i log**;
- **correlare gli eventi**: è uno dei suoi punti di forza, e più un SIEM è potente nel correlare gli eventi, più è utile;
- ==**monitorare gli accessi**: il SIEM non blocca né concede accessi (quello lo fanno firewall e sistemi di autenticazione), ma li registra e segnala quelli sospetti;==
- **segnalare in tempo reale** le anomalie;
- **monitorare e conservare** i log;
- fornire un **cruscotto** (*dashboard*);
- **monitorare utenti, sistemi e dispositivi**.

## 📡 Le sorgenti dei log

Le sorgenti possono essere moltissime:

- firewall;
- IDS (*Intrusion Detection System*);
- antispam e antivirus;
- database;
- ecc., fino al singolo **agent** installato sui computer.

## 📥 Come arrivano i log al SIEM

Ci sono due modalità di ricezione:

- **Passiva** (la più comune): il SIEM resta in ascolto su una [[Porte di rete|porta]], tipicamente la **514** (protocollo **Syslog**), e sono i dispositivi a inviargli i log.
- **Attiva:** in alcuni casi, come per i log dei **database**, è il SIEM stesso a interrogare la sorgente, inviando periodicamente delle **query** al DB.

## 🏗️ Architettura di un SIEM

![[Pasted image 20261022162835.png]]

Lo schema si legge **dal basso verso l'alto**, cioè dal livello più basso a quello più alto.

1. **Generazione:** sono i tanti **sensori** posti all'interno della rete, cioè le sorgenti dei log. Immagina una rete con molti server, dispositivi perimetrali e computer: ognuno invia i log in modo diverso, in base al suo sistema operativo. Su **Windows e Linux** il sensore è un **agent**, un software installato sulla macchina che preleva determinati log e li invia al SIEM.
2. **Collezionamento:** i log vengono raccolti e **normalizzati** (🦍→🎩).
3. **Registrazione e immagazzinamento:** i log normalizzati vengono salvati nei **database**.
4. **Analisi:** il SIEM **analizza e correla** gli eventi.
5. **Monitoraggio:** è il livello del **monitoraggio e reporting**, quello con cui lavora l'analista: console e allarmi.

> [!question] L'agent di Tactical RMM è un agent di questo tipo?
> Non proprio. Il concetto è simile (un software installato sulla macchina che dialoga con un server centrale), ma lo **scopo è diverso**:
> - l'agent di un **RMM** (*Remote Monitoring and Management*) come Tactical RMM serve a **gestire** le macchine: eseguire script, installare patch, controllare lo stato dei servizi, accedere da remoto;
> - l'agent di un **SIEM** serve a **raccogliere e inoltrare i log** di sicurezza al SIEM, in modo continuo.
>
> Esempi di agent per SIEM sono l'agent di **Wazuh**, lo **Splunk Universal Forwarder**, l'**Elastic Agent** o **NXLog**. Stessa famiglia, mestieri diversi: uno è il tecnico di manutenzione, l'altro è il cronista. 🔧📰

## 🔍 Memorizzazione e parsing

Quando i log arrivano, il SIEM per prima cosa li **memorizza**, poi inizia ad **analizzarli** tramite il cosiddetto **parser**.

> [!info] Cos'è il parsing
> Il **parsing** è l'operazione con cui un testo "grezzo" viene **scomposto e interpretato** per estrarne i singoli valori e dargli una struttura.
> Un log, di per sé, è solo una riga di testo. Ad esempio:
> `Oct 22 10:15:32 srv-db01 sshd[1234]: Failed password for admin from 203.0.113.45 port 52211`
> Il parser la legge e ne ricava dei **campi** ben distinti: data e ora, host (`srv-db01`), servizio (`sshd`), esito (`Failed password`), utente (`admin`), IP sorgente (`203.0.113.45`) e così via.
> Da un muro di testo a una scheda ordinata: è quello che permette al SIEM di cercare, filtrare e correlare i log. 🗂️

Il parser lavora sulla base di **configurazioni** fornite dall'**architetto SIEM** o dall'analista: estrae determinati valori dal log e li trasforma in una sorta di **proprietà**. Sono proprio queste proprietà che vediamo quando lavoriamo sulla console del SIEM, e possono essere tutti i parametri utili: nome del DB, dispositivo, sistema operativo, ecc.

> [!abstract] Nota personale: SIEM e intelligenza artificiale
> Il corso è del 2020: oggi i log possono essere analizzati anche tramite **intelligenza artificiale**. Noi stessi ne abbiamo sviluppata una internamente, e uno dei suoi obiettivi è proprio l'analisi dei log.

## 🦍→🎩 Log raw e log normalizzato

![[Pasted image 20261022123218.png]]

Nell'immagine, in alto c'è un log in formato **raw** (grezzo 🦍), sotto lo stesso tipo di informazione **normalizzata e filtrata** 🎩.

Il SIEM riceve i log grezzi: una lunga riga di valori separati da virgole che contiene, tra le altre cose, informazioni sul dispositivo che li ha inviati. Il SIEM li elabora (parsing e **normalizzazione**, cioè ricondurre log di sorgenti diverse a campi comuni) e li presenta in un formato **tabellare** e molto più comprensibile.

Nell'esempio normalizzato si leggono subito i campi utili: orario di inizio, indirizzo e nome host di destinazione, utente coinvolto, indirizzo dell'attaccante, ID evento, messaggio e processo.

> [!tip] Win-4625
> L'**Event ID 4625** di Windows corrisponde a "*An account failed to log on*", cioè un **tentativo di accesso fallito**. Tanti 4625 di fila sullo stesso account o dallo stesso IP sono un classico indizio di [[Attacco Brute Force|brute force]]. Un numero da tenere a mente. 🧠

## 🏷️ Campi generali di un evento

Con la normalizzazione, ogni evento viene ricondotto a una serie di **campi generali**, che ritroviamo anche negli allarmi generati dal SIEM.

- **Time:** il **timestamp** in cui è avvenuto l'evento. Può essere affiancato da altri timestamp, ad esempio quello in cui è avvenuto il parsing. Se un allarme raggruppa più log, diventa di fatto un **intervallo di tempo**.
- **Type:** il **tipo di sistema** che ha generato l'evento (sistema operativo, database, firewall, ecc.).
- **Category:** la **tipologia dell'evento**: ad esempio autenticazione, autorizzazione, avvio di un'applicazione, malware. Non ogni evento è un incidente, ed è proprio compito dell'analista stabilirlo.
- **Severity:** la **pericolosità** dell'evento, in genere su una scala da 1 a 4 (da basso a critico). La scala però varia da un SIEM all'altro.
- **Priority:** non è sempre presente; dipende dalla severity (e spesso anche dall'importanza del sistema coinvolto).
- **Device:** il **sistema che ha generato** l'evento. Può essere diviso in più sottocampi, ad esempio indirizzo IP e hostname.
- **Source** e **Destination:** indicano il **flusso** dell'evento. In un login via rete, ad esempio, la source è il sistema *da cui* l'utente ha fatto login, la destination quello *su cui* l'ha fatto. Anche queste possono essere divise in più sottocampi.
- **User:** l'**account** che ha generato l'evento, se presente. Può essere diviso in *user sorgente* e *user destinazione*. Non è sempre presente e, nella pratica, non sempre è facile da ottenere.
- **Message / Description:** un semplice **testo** che descrive l'evento.

> [!question] È vero che lo user è difficile da ottenere?
> Sì. Molti log semplicemente **non contengono l'utente**: un firewall o un router, ad esempio, vedono solo indirizzi IP e porte. Per risalire a *chi* c'era dietro un certo IP bisogna **correlare** altri log, come quelli di Active Directory, del DHCP o della VPN, e non sempre i dati bastano (IP condivisi, NAT, account di servizio...). Un IP ti dice *dove*, raramente ti dice *chi*. 🕵️

## 🚨 Regole e allarmi

L'analista deve supportare l'architetto SIEM e coordinarsi con lui nella **configurazione delle regole**, che nel tempo possono essere modificate, aggiunte o rimosse. Quando il SIEM rileva un'anomalia in base alle regole, **fa scattare un allarme**.

> [!example] Esempio di regola
> **Se** uno stesso indirizzo IP tenta di connettersi a un altro indirizzo IP **e** nel giro di **60 secondi** si registrano **più di 30 login falliti**,
> **allora** fai scattare un allarme di possibile [[Attacco Brute Force]].
> Trenta tentativi in un minuto: o è un attacco, o qualcuno soffre di amnesia acuta. 🙃

## 🖥️ Lavorare sulla console del SIEM

Un SIEM è organizzato in diverse **tab** (schede).

### 🚨 Tab degli allarmi

Un **allarme** può essere composto da **uno o più eventi**. Ad esempio, un allarme di [[Attacco Brute Force|brute force]] conterrà tutti i log dei tentativi di login falliti.

### 🔎 Tab "attività log" e ricerca attiva

L'analista non lavora soltanto sugli allarmi: può anche fare **ricerca attiva**. Per questo c'è spesso una tab di **attività log**, che mostra tutti i log che arrivano al SIEM **in tempo reale**. Applicando i dovuti **filtri**, l'analista può fare ricerche specifiche (**query**).

Alcuni esempi:

- l'analista nota che un indirizzo IP sta facendo qualcosa di anomalo: con una query si fa mostrare **tutti gli eventi correlati a quell'IP**, sia come sorgente sia come destinazione;
- una ricerca più complessa: mostrare tutti gli eventi con un certo **nome** (ad esempio quelli legati a un malware) presenti in una **rete**, indicando un indirizzo IP con la sua **subnet** e un **intervallo di tempo**.

> [!question] Cercare "malware": la parola o i nomi dei malware?
> Si intende un filtro sul **campo "nome evento"** (o sulla categoria dell'evento). In pratica si possono fare entrambe le cose: cercare tutti gli eventi che il SIEM o l'antivirus hanno classificato come malware (es. "*Malware detected*"), oppure il nome di una **famiglia specifica** di malware, se la si conosce già (es. *Emotet*).

> [!info] Cos'è una subnet
> Una **subnet** (sottorete) è una porzione di una rete IP che raggruppa un insieme di indirizzi contigui. Si indica con la notazione **CIDR**: indirizzo di rete + `/` + numero di bit fissi.
> Ad esempio `192.168.1.0/24` significa che i primi 24 bit sono fissi, quindi comprende tutti gli indirizzi da `192.168.1.0` a `192.168.1.255` (256 indirizzi). La stessa cosa si può scrivere con la **subnet mask** `255.255.255.0`.
> Nel SIEM è comodissima: invece di cercare un IP alla volta, con una sola query si interroga **un'intera rete**. Come chiedere "chi abita in questa via?" invece di bussare porta per porta. 🏘️


---

## APPUNTI

