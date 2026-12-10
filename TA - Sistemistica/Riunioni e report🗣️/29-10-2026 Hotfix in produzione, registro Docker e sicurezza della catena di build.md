---
data: 2026-10-29
tipo: riunione
titolo: 29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build
argomento: Gestione delle hotfix, catena CI/CD e sicurezza dei sistemi
tags:
  - riunione
  - hotfix
  - cicd
  - jenkins
  - kubernetes
  - docker
  - sicurezza
  - openvas
  - trivy
---

Riunione sulla revisione della **catena di build CI/CD**, sulla **gestione delle hotfix** in produzione e su una serie di interventi di **sicurezza**: registro Docker interno, secret, [[🔐Keycloak|Keycloak]], aggiornamento dei sistemi e report [[🕵️‍♀️ OpenVAS|OpenVAS]].

Si parte dalle ==**patch di Agata**==; *Adriano* produrrà i **documenti di dettaglio**.

> 📌 **Nota a margine:** è emerso anche che bisogna **fare certificazioni ed esami**.

**Indice:** [[#🏗️ 1. Catena di build CI/CD|1. Catena di build]] · [[#🚑 2. Gestione delle hotfix|2. Hotfix]] · [[#🔐 3. Sicurezza della catena e dei sistemi|3. Sicurezza]] · [[#✅ Decisioni|Decisioni]] · [[#📋 Action item|Action item]]

---

## 🏗️ 1. Catena di build CI/CD

### 1.1 Com'era e com'è

In passato i pacchetti si buildavano **dai sorgenti**, con diversi **pacchetti locali** a seconda del tipo (sviluppatore, collaudo, ecc.). Oggi non è più così: non si parte più dal ramo, ma c'è ==**un'unica linea**==.

Se si builda in locale bisogna sistemare i **puntamenti**. Nella catena [[🫖Jenkins|CI/CD]], invece, lo sviluppatore ==segnala la build da fare ma non la esegue più lui==.

Tutta la catena si basa sul **push del tag**: il [[🪝Webhook|webhook]] è l'evento che scatena la build, gestita da **[[🫖Jenkins|Jenkins]] multibranch**.

### 1.2 Il problema dei tag cross-branch

Oggi, da **qualunque branch** si pushi il tag (anche da preprod), la build parte **in default**, e nel **Jenkinsfile** è indicato il branch `main`.

L'obiettivo è consentire la build ==**solo da dev**==, ma al momento non è possibile: su Git il tag è **cross-branch**, quindi al Jenkinsfile arriva solo il tag e non il branch di provenienza.

Per questo serve un ==**piano di revisione dei Jenkinsfile**==, che sono **tanti**, e bisogna **controllare i pacchetti uno per uno**.

### 1.3 Ambienti, versioni e Helm

L'obiettivo è che lo sviluppatore **buildi in default**: ogni build con tag diventa la **`latest`** di quello sviluppatore.

Negli altri ambienti (collaudo, ecc.) si usano gli **Helm file** ([[⎈Helm|Helm]]), che forniscono le **configurazioni** e indicano ==quale versione di ciascun microservizio deve salire== in quell'ambiente, a parità di pacchetto.

L'ambiente più aggiornato è **dev**, mentre gli altri (es. collaudo) sono **indietro**. Quando un pacchetto viene proposto da collaudo in **preprod**, può quindi essere più vecchio di quello presente in dev. Per gestire questa evoluzione vanno modificati i Jenkinsfile.

In **produzione** un pacchetto contiene **molti microservizi**, ciascuno corrispondente a una **revisione di tag**. A un certo punto si ottiene il **pacchetto completo**, il cosiddetto **Full Monty** (es. la 1.0 del pacchetto Helm), con tutti i microservizi, che va **alle aziende**.

I **puntamenti** stanno nell'**Helm chart**, sulla base di quelli forniti dallo sviluppatore in fase di deploy.

---

## 🚑 2. Gestione delle hotfix

> Che cos'è una hotfix: [[🚑 Hotfix]]

### 2.1 Il problema delle patch in produzione

Se emerge un problema in produzione, lo sviluppatore che deve patchare ha una versione ==**molto più aggiornata**== rispetto agli altri ambienti e deve far convivere la patch con gli altri pacchetti.

In particolare deve stare attento a ==**quale database puntare**==: i DB evolvono insieme ai pacchetti e possono nascere **conflitti**.

### 2.2 La soluzione: namespace di produzione hotfix

Si crea un ==**namespace di produzione hotfix**== su [[👨‍✈️Kubernetes|Kubernetes]], con almeno i **server di base** comuni a tutti i software (**MySQL**, **PostgreSQL**, ecc.).

- Quando c'è un'anomalia, bisogna avere **pronti gli script di puntamento** dalla produzione verso l'ambiente hotfix.
- Serve una ==**procedura di verifica di tutti i puntamenti**==: l'Helm chart di collaudo contiene tutti i puntamenti dell'ambiente hotfix di preproduzione.
- Il **runtime è identico** a quello di produzione, ma punta a **database diversi** (eventualmente ribaltati): ==serve piena cognizione di causa== su quello che si sta facendo.
- Per via del **carico macchina**, dopo la patch ==**l'ambiente hotfix va eliminato**== (altrimenti se ne accumulano troppi), ma **i namespace restano**.

### 2.3 Flusso della hotfix

1. Da **GitLab** si stacca un **branch hotfix** e si applica la patch.
2. Il **tag** ha un **prefisso controllato da Jenkins**: se inizia con `hotfix`, la build va nell'ambiente **hotfix di produzione**.
3. Una volta **certificata** la patch, si **aggiorna l'Helm** e la si porta in **produzione**.

### 2.4 Prime patch: Agata

Le prime patch da implementare sono quelle di ==**Agata**==, perché sono **minimali** e ad **uso interno**.

> [!info] Cos'è Agata
> Agata è il **gestionale interno del personale**: raccoglie i dati dei dipendenti, il **monte ore**, **ferie e permessi** e permette il **caricamento di documenti** (es. le ricevute del parcheggio).
> 
> Da qui il criterio con cui è stata scelta per le prime patch: *uso interno* riguarda l'==**impatto operativo**== (un disservizio non arriva a nessun cliente esterno), non la sensibilità del contenuto, che sono comunque **dati personali dei dipendenti**.

*Adriano* produrrà i **documenti di dettaglio**. La cosa più importante sono le ==**checklist delle attività**==.

---

## 🔐 3. Sicurezza della catena e dei sistemi

### 3.1 Migrazione da Docker Hub a un registro interno

Oggi tutte le immagini sono su **Docker Hub**, con **problemi di sicurezza** dovuti ai puntamenti presenti lì. Inoltre facciamo **centinaia di build**: conviene passare a un ==**registro Docker interno**== ([[Docker Registry]]); qualcosa di simile lo facciamo già con **GitLab**.

- Capire **come installarlo**.
- Conservare le build ma **cancellare quelle vecchie**, ==tranne quelle di produzione==.

### 3.2 Secret su GitLab e Kubernetes

Su **GitLab** tutti i **secret** vanno spostati in una ==**cartella non accessibile a nessuno**==. Quando viene preso il sorgente da buildare, il **Jenkinsfile** recupera, tramite il **nome del pacchetto**, i secret di quel pacchetto per l'ambiente **Dev**.

È importante portare i secret anche su ==**K8s**==.

### 3.3 Keycloak e vecchi puntamenti

Vanno dismesse le istanze obsolete, a partire da ==**[[🔐Keycloak|Keycloak]]**==, il più critico perché **non è aggiornato**.

Aggiornarlo non basta: vanno sistemati anche ==**tutti i pacchetti che puntano a quel DNS**==. Serve una **ricerca estesa su GitLab** per individuarli.

### 3.4 Aggiornamento dei sistemi

Per ogni sistema, soprattutto quelli **critici** che lavorano **a catena** come **GitLab** e **SonarQube**, va pianificato l'**aggiornamento**, trovando un ==**metodo sicuro per aggiornarli**==.

#### 3.4.1 Policy di aggiornamento delle macchine

Serve una ==**policy di aggiornamento delle macchine**==, a partire da un **censimento di tutte le problematiche**, o almeno di quelle **critical**.

#### 3.4.2 Vulnerabilità critical di Trivy agli sviluppatori

Nei **Jenkinsfile** ci sono già delle **automazioni sui pacchetti**, come **Trivy**. Si potrebbe preparare uno ==**script che raccoglie tutte le vulnerabilità critical rilevate da Trivy**== e le invia **via email agli sviluppatori**.

Questa attività dovrei seguirla **io**.

### 3.5 Report di vulnerabilità OpenVAS

Vanno gestiti i **report di vulnerabilità** di [[🕵️‍♀️ OpenVAS|OpenVAS]] in modo da capire se si tratta di ==**vere vulnerabilità o di semplici best practice**==, perché la rilevanza di una vulnerabilità **dipende dall'ambiente**.

---

## ✅ Decisioni

### 🚑 Gestione delle hotfix

- Si crea un **namespace di produzione hotfix**; l'ambiente hotfix si elimina dopo ogni patch, il namespace resta
- Il **prefisso `hotfix`** nel tag determina il deploy nell'ambiente hotfix di produzione
- Le prime patch sono quelle di **Agata**

### 🔐 Sicurezza della catena e dei sistemi

- Si migra da **Docker Hub** a un **registro Docker interno**

---

## 📋 Action item

### 🏗️ Catena di build CI/CD

- [ ] Preparare il **piano di revisione dei Jenkinsfile** e controllare i pacchetti uno per uno
- [ ] Trovare un modo per consentire la build **solo da dev** nonostante i tag cross-branch

### 🚑 Gestione delle hotfix

- [ ] Creare il **namespace di produzione hotfix** con i server di base (MySQL, PostgreSQL, ecc.)
- [ ] Preparare gli **script di puntamento** dalla produzione all'ambiente hotfix
- [ ] Scrivere la **procedura di verifica dei puntamenti**
- [ ] Configurare in Jenkins la gestione del **prefisso `hotfix`** nei tag
- [ ] **Adriano**: produrre i **documenti di dettaglio** per le patch di **Agata**
- [ ] Preparare le **checklist delle attività** per le hotfix

### 🔐 Sicurezza della catena e dei sistemi

- [ ] Valutare e installare il **registro Docker interno**, con pulizia delle build vecchie (tranne produzione)
- [ ] Spostare i **secret** in una cartella protetta su GitLab e farli recuperare dal Jenkinsfile; portarli anche su K8s
- [ ] Aggiornare o dismettere **Keycloak** e cercare su GitLab **tutti i pacchetti che puntano al suo DNS**
- [ ] Definire un **metodo sicuro di aggiornamento** per i sistemi critici (GitLab, SonarQube)
- [ ] Scrivere la **policy di aggiornamento delle macchine**
- [ ] **Censire le problematiche** dei sistemi, almeno quelle critical
- [ ] Preparare lo **script** che raccoglie le **critical di Trivy** e le invia via email agli sviluppatori (io)
- [ ] Impostare la **valutazione dei report OpenVAS** (vulnerabilità reale o best practice)

### 📌 Altro

- [ ] **Certificazioni ed esami**

---

## 📝 Appunti
