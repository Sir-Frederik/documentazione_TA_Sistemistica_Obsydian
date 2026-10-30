Sistema di **gestione delle identità e degli accessi** (IAM). Fornisce funzionalità come **Single Sign-On (SSO)**, ovvero la possibilità di autenticarsi una volta sola per accedere a più applicazioni diverse.

In pratica è il **buttafuori unico** 🕴️ di tutte le applicazioni aziendali: invece di far gestire login, password e permessi a ogni singola app, se ne occupa lui per tutte. È open source e nasce in casa **Red Hat**.

---

## 🏨 L'analogia dell'hotel

Immagina un grande hotel.

Arrivi alla **reception** e mostri il documento **una volta sola**. In cambio ricevi una **tessera magnetica** 💳 che apre la tua stanza, la palestra e la piscina, ma non la cucina né l'ufficio del direttore. Le porte non ti chiedono il documento: si fidano della tessera, perché sanno che l'ha programmata la reception.

- La **reception** è Keycloak.
- La **tessera** è il **token**.
- Le **porte** sono le applicazioni, cioè i **client**.
- Le stanze che la tessera può aprire sono i **ruoli**.
- La tessera **scade** al check-out: se vuoi restare, passi dalla reception a rinnovarla (il **refresh token**).

Il vantaggio è enorme: le app non vedono mai la tua password, e se un dipendente lascia l'azienda basta disattivarlo in un posto solo per chiudergli tutte le porte in un colpo. 🚪🔒

---

## 🧱 I concetti chiave

### 🏰 Realm
È uno **spazio isolato** con i propri utenti, applicazioni, ruoli e regole. Due realm non si vedono tra loro: è come avere due hotel diversi della stessa catena. Esiste sempre il realm **`master`**, che serve **solo ad amministrare Keycloak** e non andrebbe mai usato per le applicazioni.

### 🧩 Client
È un'**applicazione** che delega il login a Keycloak: un sito web, un'API, [[🫖Jenkins|Jenkins]], GitLab... Ogni client ha i suoi indirizzi di ritorno autorizzati (**redirect URI**), cioè le pagine verso cui Keycloak può rimandare l'utente dopo il login.

### 👥 Utenti, gruppi e ruoli
Gli **utenti** possono essere organizzati in **gruppi**, e a utenti o gruppi si assegnano dei **ruoli**. I ruoli possono valere per tutto il realm (**realm role**) o per una singola applicazione (**client role**): ad esempio `admin` su un'app e semplice `viewer` su un'altra.

### 🗂️ User Federation
Keycloak non deve per forza custodire gli utenti nel proprio database: può **leggerli da una directory esistente** via LDAP, come [[Active Directory]] o [[FreeIPA]]. È come se la reception, invece di tenere un proprio registro, consultasse direttamente l'anagrafe.

### 🌍 Identity Brokering
Permette di fare login **tramite un altro provider**, ad esempio "Accedi con Google" o "Accedi con GitHub". Keycloak fa da intermediario e poi rilascia comunque i propri token.

### 🛡️ Authentication Flow
Sono i **passaggi del login**, e si possono personalizzare: password, codice OTP sullo smartphone (**MFA**), conferma via email e così via.

---

## 🗣️ I protocolli che parla

Keycloak non inventa niente: usa standard aperti, così qualunque applicazione può dialogarci.

- **OpenID Connect (OIDC)** è il più usato oggi ed è costruito sopra **OAuth 2.0**. Lavora con token in formato **JWT**.
- **SAML 2.0** è più anziano e basato su XML, ma ancora molto diffuso nel mondo enterprise.

I token principali sono tre: l'**access token** (la tessera per entrare nelle API), l'**ID token** (dice *chi* sei) e il **refresh token** (serve a rinnovare l'access token senza rifare il login).

---

## 🔄 Come funziona un login, passo passo

1. Apri un'applicazione e non sei autenticato.
2. L'app ti **reindirizza alla pagina di login di Keycloak**.
3. Inserisci le credenziali (ed eventualmente il codice MFA) **su Keycloak**, non sull'app.
4. Keycloak ti rimanda all'app con un **codice** temporaneo.
5. L'app scambia il codice con Keycloak e riceve i **token**.
6. Da quel momento l'app usa l'access token per chiamare le API, che ne verificano la **firma** con le chiavi pubbliche di Keycloak.

Se poi apri una seconda applicazione dello stesso realm, al punto 3 Keycloak ti riconosce già e non ti chiede nulla: questo è il **Single Sign-On**. ✨

---

## 🎯 Perché "non basta aggiornarlo"

È il punto emerso in riunione, e il dettaglio più importante da capire.

Ogni token rilasciato da Keycloak contiene un campo chiamato **issuer** (`iss`), cioè l'indirizzo di chi l'ha emesso, ad esempio:

```json
"iss": "https://sso.azienda.it/realms/interno"
```

Le applicazioni sono configurate con quell'indirizzo e **rifiutano qualunque token che arrivi da un issuer diverso**. Quindi, se con l'aggiornamento Keycloak cambia **nome DNS** o **percorso**, tutte le app che hanno scritto il vecchio indirizzo nella loro configurazione smettono di accettare i login. 💥

C'è poi una trappola classica per chi parte da versioni vecchie: fino alla versione 16 la distribuzione standard di Keycloak girava su [[☕WildFly]] e i suoi indirizzi contenevano `/auth` (es. `https://sso.azienda.it/auth/realms/interno`). Dalla 17 è passato su **Quarkus** e il `/auth` è sparito dal percorso predefinito. Risultato: aggiornare il server senza sistemare i client significa rompere tutto.

Ecco perché, oltre all'aggiornamento, serve la **ricerca estesa su GitLab** 🔍 per trovare ogni pacchetto che contiene il vecchio indirizzo (issuer, URL del server di autenticazione, redirect URI) e correggerlo.

---

## 🚨 Perché è il sistema più critico

Keycloak è la **porta d'ingresso di tutto**. Se ha una vulnerabilità, il rischio non riguarda un'applicazione sola ma **tutte quelle che si fidano di lui**: chi riesce a falsificare un token o a entrare nella console di amministrazione ha in mano le chiavi dell'intero hotel. 🗝️

Per questo un Keycloak non aggiornato è un bersaglio ideale per le [[CVE e vulnerabilità|CVE]] note, e merita priorità alta.

---

## 🛡️ Buone pratiche da ricordare

- Tenerlo **aggiornato**, leggendo le note di migrazione di **ogni versione saltata**.
- Fare sempre un **backup del database** (spesso [[⛃ PostgreSQL|PostgreSQL]]) prima di aggiornare, perché all'avvio la nuova versione modifica lo schema in automatico.
- Usare il realm `master` **solo per l'amministrazione**, mai per le applicazioni.
- **Non esporre la console di amministrazione** su Internet.
- Attivare la **MFA** almeno per gli amministratori.
- Servirlo sempre in **HTTPS** con [[Certificati SSL E TLS|certificati validi]].
- Indicare l'indirizzo pubblico in modo **esplicito e stabile** nella configurazione, così da non cambiare issuer per errore.

---

## 🧠 In una frase

> **Keycloak** = la reception dell'hotel 🏨: controlla chi sei **una volta sola**, ti dà una tessera (**token**) e tutte le porte (**client**) si fidano di lei. Se la reception cambia indirizzo, bisogna avvisare tutte le porte. 💳🚪

*Vedi anche:* [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build]]
