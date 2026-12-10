Primo giorno di tirocinio (1 aprile 2026): due call di introduzione.
- **Call con Adriano**: obiettivi del lavoro, censimento, vulnerabilità e ISO 27001.
- **Call con Alessandro**: infrastruttura di deploy (Kubernetes, OVH), monitoraggio e sicurezza.

# **1. Obiettivi generali** *(Adriano)*

- Accedere alle infrastrutture tramite **PuTTY**, facendo molta attenzione a **non cancellare nulla**.
- Recuperare le **chiavi di accesso** (SSH) e individuare le macchine Unix/Linux.
- Fare l'**elenco di tutti i componenti** dell'infrastruttura e raccoglierlo in un **repository**, da tenere aggiornato. La documentazione va rifatta da zero.
- Tutta questa documentazione serve per la certificazione **ISO 27001** (vedi sezione 4).

---

# **2. Infrastruttura di deploy** *(Alessandro)*

### Kubernetes

- Come infrastruttura di deploy usiamo [[👨‍✈️Kubernetes]], che orchestra i container su un insieme di macchine (nodi).
- Tutte le macchine del cluster Kubernetes vengono da [[OVH Cloud]] (servizio gestito).
- Gli ambienti sono separati per nome tramite i **namespace** (negli appunti originali "webspaces").
    - Elenco dei nostri ambienti/namespace: *da completare*

### Macchine singole su OVH

- Oltre al cluster, su OVH ci sono anche **macchine singole** (VM non gestite da Kubernetes).
- Sono le macchine più vecchie: i sistemi operativi vanno aggiornati.
- In passato si usava la versione **107**, ora deprecata. *Da verificare a cosa si riferisse* (versione del SO? immagine?).

### Macchine in locale

- Abbiamo una sola macchina in locale (on-premise), quella di **SVN**.

### Macchine collegate tra loro

- In alcuni casi le macchine dipendono l'una dall'altra, per esempio quelle legate a **Jenkins** (CI/CD). Va tenuto presente durante il censimento.

---

# **3. Vulnerabilità e aggiornamenti**

### CVE

- Tutti i pacchetti, i software e i sistemi operativi hanno **vulnerabilità note**, le [[CVE e vulnerabilità | CVE]], ognuna con un proprio identificativo.
- Ogni giorno esce un **bollettino** con le nuove vulnerabilità, che va controllato.
- Molte vulnerabilità sono sfruttabili via rete; esistono strumenti appositi per individuarle.
- Anche i **sistemi di deployment** hanno vulnerabilità, non solo i server.

### Stato dei server

- Alcuni server sono **senza aggiornamenti da 6 anni**.
- Bisogna **catalogare tutti i server con la versione** di sistema operativo e software.
- Bisogna creare una **catena (processo) di aggiornamento** dei server.

### Assessment

- Si parte dall'**assessment** di server, macchine e database.

### OpenVAS

- [[🕵️‍♀️ OpenVAS]] è uno **scanner di vulnerabilità**: analizza un server e produce un report dettagliato delle vulnerabilità note trovate (pacchetti, servizi, configurazioni).
- Lo usiamo per individuare cosa va aggiornato, a partire dalle macchine vecchie di OVH.

---

# **4. Certificazione ISO 27001**

- Entro fine anno dobbiamo ottenere la certificazione **ISO/IEC 27001** (negli appunti originali "2701").
- È lo standard per il **sistema di gestione della sicurezza delle informazioni** (SGSI): non riguarda solo la rete, ma anche processi, accessi, documentazione e gestione dei rischi.
- Il documento di riferimento ce l'ha [[Genny]].

---

# **5. Monitoraggio e alert**

### Zabbix

- Con **Zabbix** monitoriamo sia i server in cloud sia il cluster Kubernetes.
- Ultimamente ci sono stati problemi con i **pod di Zabbix** sul cluster.

### Grafana

- **Grafana** serve a visualizzare in dashboard le metriche del cluster Kubernetes (risorse, stato dei nodi e dei servizi, traffico).

### SIEM

- Definire delle **regole per gli alert** nella parte **SIEM** (raccolta e correlazione degli eventi di sicurezza).

---

# **Cose da fare**

- [ ] Recuperare le chiavi di accesso alle macchine
- [ ] Censire tutti i componenti e i server, con versioni, in un repository
- [ ] Fare l'assessment di server, macchine e database
- [ ] Aggiornare lo scan con OpenVAS
- [ ] Definire la catena di aggiornamento dei server
- [ ] Definire le regole di alert per il SIEM
- [ ] Chiedere a Genny il documento per la ISO 27001
- [ ] Capire a cosa si riferisce la "107" deprecata
- [ ] Completare l'elenco dei namespace/ambienti Kubernetes

---

> [!note]- Appunti originali: call con Adriano
> vedere le infrastrutture tramite putty facendo attenzione a cancellare le cose. prenere le chiavi, cercare unix. serve l'elenco di tutti i componenti, fare un repository, deve essere aggiornato e rifatto da zero, fare la documentazione per **2701**
>
>
>
> Mettere delle regole per gli alert, parte siem. 
> Partiamo dall' assessement, server macchina e DB. CI sono casi in cui le macchine sono collegate, come jetkins.
>
>
> Vulnerabilità trasferite tramite rete, ci sono dei tools. tutti i pacchetti, i software, i sistemi operativi, hanno delle vulnerabilità note "[[CVE e vulnerabilità | CVE]]". hanno un identificativo, tutti i giorni c'è un bollettino che deve essere visto. 
> Bisogna catalogare tutti i nostri server, con la versione.
> Ci sono dei server che hanno **6 anni** senza aggiornamento.
>  creare una catena per aggiornare i server. Anche i sistemi di deployment, hanno delle vulnerabilità.

> [!note]- Appunti originali: call con Alessandro
> Come infrastruttura di deploy usiamo [[👨‍✈️Kubernetes]], usi un'insieme di macchine. Su [[OVH Cloud]] ci sono le machine più vecchie con sistemi che si devono aggiornare con [[🕵️‍♀️ OpenVAS]].
> openvass è una piattaforma di monitoraggio che puoi fare una scanzione e fa un report diagnostico accurato del server. conn ovh sono macchine singole.
>
> Prima usavano 107 che è deprecato, dobbiamo aggiornare i SO.
>
> Devo aggiornare lo scan.
>
>
> COn zabbix monitoro i server in cloud e kubernetes. 
>
>
> Kubernetes:
>  tutti gli ambienti sono divisi per nome e sono nel webspaces. I nostir ambienti sono.
>
>  Grafana: che serve a monitorare la rete del clusting di kubern. 
>
> Dobbiamo ricevere entro fine anno la certificazione ISo 2701. RIguarda la sicurezza della rete.
>
>
> chiedere documento a Genny.
> Ultimamente c'erano de problemi con pod di zabbix. tutte le macchine di cukeubernates vengon da ovh cloud.
>
> Abbiamo una sola macchina in locale svn.
