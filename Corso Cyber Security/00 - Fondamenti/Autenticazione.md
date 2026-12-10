---
tags:
  - fondamenti
  - aaa
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## 🪪 Cos'è l'autenticazione

> [!note] Definizione
> L'**autenticazione** (*Authentication*) è il processo che verifica che un utente o un sistema sia **davvero chi dichiara di essere**, cioè ne verifica l'**identità**.

È la prima "A" del [[Modello AAA]].

I computer usano la **crittografia** e appositi **protocolli** per svolgere i controlli di autenticazione. È un po' come quando riceviamo una lettera e controlliamo il mittente e il timbro postale per capire se viene davvero da chi dice di essere. ✉️

> _"EHY! Chi siete?  Cosa Fate? Cosa portate? Sì ma quanti siete? Un fiorino!"_ 
> Gabelliere toscano di fine 1400 dc
## 👨‍🌾 I 5 fattori di autenticazione

Nella sicurezza informatica l'autenticazione degli utenti si basa su **5 fattori**:

1. qualcosa che **conosci**;
2. qualcosa che **possiedi**;
3. qualcosa che **sei**;
4. qualcosa che **fai**;
5. un **luogo** in cui ti trovi.

### 🧠 1) Qualcosa che conosci

Si riferisce a un'informazione che hai in mente, come una **password**, un **PIN** o la risposta a una **domanda di sicurezza**. È un metodo facile da implementare, ma anche facile da sottrarre, ad esempio con il **phishing** (vedi [[Ingegneria sociale]]), il **credential stuffing** o lo **shoulder surfing**.

> [!question]- Credential stuffing e shoulder surfing: cosa sono?
> **Credential stuffing.** Ogni anno vengono rubati e pubblicati online milioni di username e password, sottratti ai siti più vari. Gli attaccanti prendono queste liste e le provano in automatico su **altri** siti (email, banche, social), contando sul fatto che molte persone usano **la stessa password ovunque**. Se hai usato la stessa password per il forum di cucina e per la posta aziendale, basta che il forum venga violato perché anche la posta sia a rischio. È una variante dell'[[Attacco Brute Force|attacco brute force]], ma molto più efficace, perché non tira a indovinare: usa credenziali vere. La difesa: **una password diversa per ogni servizio** (con un password manager) e l'**MFA**. 🔑🔁
> **Shoulder surfing.** Letteralmente "fare surf sulla spalla": è il più semplice degli attacchi, e consiste nello **sbirciare** mentre qualcuno digita la password o il PIN, o legge dati riservati sullo schermo. Succede al bancomat, in treno, in ufficio, al bar. Non servono strumenti informatici, bastano un paio d'occhi curiosi (o una telecamera ben piazzata). La difesa: coprire la tastiera mentre si digita, fare attenzione a chi c'è intorno e usare un [[Riservatezza#🏢 Sicurezza fisica|filtro privacy]] sullo schermo. 👀

### 📱 2) Qualcosa che possiedi

![[bugs-daffy.gif|215]]

È il cosiddetto **fattore di possesso**: un oggetto fisico di cui devi disporre per autenticarti. Ad esempio:

- una **smart card**;
- una chiave di sicurezza come la **YubiKey**;
- uno **smartphone** con un'app di autenticazione (es. Microsoft Authenticator);
- un **codice via SMS**.

La domanda a cui risponde è: possiedi davvero quel dispositivo registrato? Dimostralo! 🤨

### 🧬 3) Qualcosa che sei

È chiamato anche **fattore intrinseco** o **biometrico**. Si basa su un tratto biologico unico, come l'**impronta digitale**, il **riconoscimento facciale**, il disegno dell'**iride**, ~~il tuo DNA~~ o l'**impronta vocale**.

Hai questo fattore sempre con te ed è molto pratico. Il problema è che, se qualcuno ti ruba i dati biometrici, **cambiarli è quasi impossibile**: non è come cambiare una password, dovresti contattare un ottimo chirurgo. Per questo le aziende che conservano dati biometrici devono proteggerli al **massimo livello**.

> [!info]- Dove finisce la mia impronta quando sblocco l'app della banca?
> Buone notizie: sugli smartphone moderni l'impronta (o il volto) **non lascia mai il telefono**. Non viene salvata come immagine, ma come un modello matematico custodito in una zona protetta del processore (su Android si chiama *TEE*, *Trusted Execution Environment*), separata dal resto del sistema. Le app, banca compresa, **non ricevono mai la tua impronta**: il telefono dice loro solo "sì, è lui" oppure "no".
> In pratica, quando sblocchi l'app della banca con il dito, l'impronta sblocca una **chiave crittografica** salvata nel telefono, ed è quella chiave a dimostrare la tua identità alla banca. Stai quindi combinando due fattori: qualcosa che **sei** (il dito) e qualcosa che **possiedi** (il telefono registrato).
> Il rischio vero, su un telefono, non è tanto il furto dell'impronta, quanto un sistema **non più aggiornato**: vale la pena controllare ogni tanto la data della patch di sicurezza nelle impostazioni. 📲

### 👆 4) Qualcosa che fai

Uno schema di sblocco sul touchscreen, un gesto personalizzato, la soluzione di un puzzle, persino fischiettare un motivetto: sono tutti **fattori di azione**. Si basano su un **comportamento** e non su una caratteristica biologica.

### 📍 5) Un luogo in cui ti trovi

È il **fattore di localizzazione**: ti autentica in base alla tua posizione fisica, di solito determinata tramite **geolocalizzazione**, **indirizzo IP** o **vicinanza** a un dispositivo registrato.

Ad esempio, con il **geofencing** lo smartphone può aprire la serratura di una porta quando sei molto vicino. Molte reti aziendali usano inoltre criteri di **accesso condizionato**, con strumenti come **Microsoft Entra ID** o **Okta**, per bloccare gli accessi dai Paesi in cui l'azienda non opera.

## 🔢 Numero di fattori

- **Autenticazione a singolo fattore** (**SFA**, *Single-Factor Authentication*): si usa un solo fattore. Oggi **non è affatto sicura** per proteggere dati importanti.
- **Autenticazione a più fattori** (**MFA**, *Multi-Factor Authentication*): combina **due o più fattori diversi**. Con due fattori si parla di **2FA**.

> [!warning] Attenzione alla categoria
> Conta il **tipo** di fattore, non il numero di passaggi. Una password seguita da un PIN resta una **SFA**, perché sono due cose che *conosci*. Una password seguita da una notifica push sul telefono, invece, è una vera **2FA**: qualcosa che conosci più qualcosa che possiedi.

Secondo Microsoft, l'MFA è in grado di bloccare oltre il **99,9%** dei tentativi automatizzati di compromissione degli account.

L'MFA però **non è impenetrabile**: si può aggirare con tecniche di [[Ingegneria sociale|ingegneria sociale]], ad esempio bombardando l'utente di notifiche push finché, esasperato, non ne approva una (*MFA fatigue*), oppure con pagine di phishing che rubano anche il codice in tempo reale. Per questo va affiancata alla **formazione** degli utenti e **rivista nel tempo**, invece di attivarla una volta e dimenticarsene.

---

## APPUNTI

