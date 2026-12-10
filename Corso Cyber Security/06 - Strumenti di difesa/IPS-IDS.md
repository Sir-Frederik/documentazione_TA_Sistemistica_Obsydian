---
tags:
  - difesa
corso: SOC Analyst Junior
fonte: Udemy
---

## 🚨 IDS e IPS

**IDS** (*Intrusion Detection System*) e **IPS** (*Intrusion Prevention System*) si differenziano soprattutto a **livello operativo**. Fanno parte dei [[Device e software di protezione]].

### 👁️ IDS: rileva

> [!note] Definizione
> L'**IDS** è un sistema, software o hardware, posto all'interno della rete con lo scopo di **rilevare** (*detection*) e identificare accessi non autorizzati o attacchi informatici. Quando li trova, **genera un allarme**.

### ✋ IPS: rileva e blocca

> [!note] Definizione
> L'**IPS** fa la stessa cosa, ma oltre a generare l'allarme può **bloccare il pacchetto**. Quando il traffico corrisponde a delle **signature** (firme) che confermano che è in corso un attacco, l'IPS può decidere in autonomia di **fermarlo prima che provochi danni**.

> [!tip] In sintesi
> L'IDS è l'allarme di casa: suona, ma il ladro deve fermarlo qualcun altro. L'IPS è il buttafuori: se non sei in lista, non entri. 🚪
> Per questo, a livello tecnico, l'IDS di solito lavora su una **copia** del traffico, mentre l'IPS sta **in linea** (*inline*), cioè il traffico ci passa attraverso, e così può bloccarlo.

## 🗂️ Tipologie

A seconda di come vengono impiegati, IDS e IPS si classificano in:

1. **Network-based (NIDS/NIPS):** controllano tutta la rete per riscontrare qualsiasi traffico sospetto, analizzando i protocolli e ogni singolo pacchetto.
2. **Wireless (WIPS):** *Wireless Intrusion Prevention System*, si occupano del monitoraggio della rete **wireless**.
3. **Network Behaviour Analysis (NBA):** esaminano il traffico di rete per riconoscere **comportamenti inusuali**.
4. **Host-based (HIDS/HIPS):** controllano un **singolo host**, analizzando tutte le attività sospette che avvengono su quella macchina. Di solito funzionano tramite l'installazione di un **agent**.

> [!example] Esempio di Network Behavior Analysis
> Un utente si connette di solito alle 9:00 e si disconnette alle 18:00. Se un dispositivo rileva una sua attività alle 4:00 di notte, viene segnalata un'**anomalia**: un comportamento che si discosta dalla normalità (la cosiddetta *baseline*). O è un attacco, o qualcuno ha un attacco di sonnambulismo stacanovista🌙

## 📍 Dove si installano

Dipende dal tipo.

**Host-based (HIDS/HIPS).** Si installano direttamente **sui server** e sulle macchine da proteggere, sotto forma di **agent**. Ognuno protegge solo la macchina su cui gira: controlla file modificati, processi strani, login sospetti. Un esempio tipico è Wazuh, con un agent su ogni server.

**Network-based (NIDS/NIPS), come Snort.** Non si installano sui server da proteggere, ma su una **macchina dedicata** (server fisico, VM o anche un mini PC) posizionata in un punto della rete da cui passa il traffico da osservare. Snort gira soprattutto su Linux (esiste anche per Windows) e ha bisogno di schede di rete collegate nel punto giusto. Ci sono due modi di collegarlo:

- **Come IDS, in ascolto:** la macchina si collega a una **porta mirror** dello switch (detta anche *SPAN*), che le invia una copia di tutto il traffico, oppure a un **TAP**, un piccolo dispositivo che "sdoppia" il cavo. Snort vede tutto ma non tocca niente.
- **Come IPS, in linea:** la macchina si mette **in mezzo** al traffico, tipicamente tra il [[Firewall 🔥🧱|firewall]]/router e la rete interna, con due schede di rete. Il traffico entra da una ed esce dall'altra, e Snort può scartare i pacchetti malevoli.

**Direttamente sul firewall.** È una terza strada molto comune: firewall open source come **pfSense** e **OPNsense** offrono Snort e Suricata come pacchetti, e molti firewall commerciali (Fortinet, Palo Alto, ecc.) hanno l'IPS già integrato. Così non serve una macchina in più, perché il firewall è già in linea per definizione.

Tecnicamente si potrebbe installare Snort anche sul server stesso, ma vedrebbe solo il traffico di quella macchina: a quel punto conviene un HIDS, che fa quel lavoro meglio.

## 🤝 Perché usare IDS e IPS insieme

Visto che l'IPS rileva *e* blocca, viene da chiedersi perché non usare solo quello. I motivi sono diversi.

**Falsi positivi.** L'IPS blocca davvero il traffico, quindi un falso positivo si trasforma in un servizio interrotto (un gestionale che smette di funzionare, un cliente che non riesce a collegarsi). Per questo in modalità blocco si attivano solo le regole più affidabili. L'IDS invece si limita a segnalare, quindi può usare regole molto più ampie e "sospettose" senza fare danni: al massimo genera un allarme in più per l'analista. In pratica l'IPS ferma gli attacchi più evidenti, l'IDS dà visibilità su tutto il resto.

**Posizionamento.** L'IPS, stando in linea, si mette di solito al **perimetro**, dove passa il traffico da e verso Internet: metterne ovunque nella rete interna sarebbe costoso e rischioso. L'IDS invece può osservare una copia del traffico in tanti punti interni, vedendo anche il traffico tra macchine della stessa rete (*east-west*). È proprio quello che genera un attaccante quando, una volta entrato, si sposta da un computer all'altro (*lateral movement*).

**Prestazioni e disponibilità.** Tutto il traffico deve attraversare l'IPS: se è lento rallenta la rete, se si guasta può bloccarla. L'IDS lavora "a lato", quindi non aggiunge ritardi e, se si rompe, la rete continua a funzionare.

**Difesa a strati.** Nessuno strumento è perfetto: se un attacco supera l'IPS, l'IDS può ancora accorgersene. In più entrambi inviano i loro log al [[SIEM - Security Information and Event Management|SIEM]], che li correla con tutto il resto.

Spesso, tra l'altro, il software è lo stesso (Suricata o Snort) configurato in due modi diversi: **in linea** dove serve bloccare, **in ascolto** dove serve vedere. Molti firewall di nuova generazione hanno anche l'IPS integrato.

## 🧰 Esempi di IDS/IPS

Quelli citati nel corso (2020):

- **Snort**
- **Suricata**
- **Security Onion**: più che un singolo IDS, è una distribuzione Linux che raccoglie diversi strumenti di monitoraggio della rete (tra cui proprio Suricata).

> [!abstract] Aggiornamento 2026
> Snort (oggi alla versione 3) e Suricata sono ancora i due IDS/IPS open source di riferimento, e Security Onion è ancora attivo. A questi si affianca spesso **Zeek**, per l'analisi del traffico di rete, mentre come HIDS è molto diffuso **Wazuh**, che fa anche da SIEM.

---

## APPUNTI

