---
tags:
  - fondamenti
  - aaa
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## 🎫 Cos'è l'autorizzazione

> [!note] Definizione
> L'**autorizzazione** (*Authorization*) stabilisce **cosa può fare** un utente o un sistema dopo essere stato autenticato: a quali risorse può accedere e con quali permessi (lettura, scrittura, modifica...).

È la seconda "A" del [[Modello AAA]]. Prima l'[[Autenticazione|autenticazione]] stabilisce **chi sei**, poi entra in gioco l'autorizzazione, che stabilisce **cosa puoi fare**.

L'autorizzazione è il filtro che garantisce che **le persone giuste** abbiano **l'accesso giusto**, **per i motivi giusti**, e nient'altro.

## ❓ Perché è importante

**Protegge l'integrità.** L'autorizzazione crea dei **livelli di accesso**: molti utenti possono magari **vedere** un certo dato, ma solo un gruppo più ristretto può anche **modificarlo**. Limitando chi può modificare un sistema o i suoi dati, se ne protegge l'[[Integrità|integrità]] (e, limitando chi può vederli, anche la [[Riservatezza|riservatezza]]).

**Migliora l'esperienza dell'utente.** Ognuno vede sullo schermo solo i dati e le funzioni che lo riguardano e per cui è autorizzato, senza essere sommerso da tutto il resto.

## 🗂️ Modelli di autorizzazione

### 1) Controllo degli accessi basato sui ruoli (RBAC)

Il *Role-Based Access Control* assegna le autorizzazioni ai **ruoli** (contabili, amministratori di sistema, HR...) e poi assegna gli **utenti** a quei ruoli. È il modello **più diffuso** nelle aziende, perché si adatta bene al variare del numero di utenti (speriamo in aumento 🤞): chi entra in azienda riceve il suo ruolo e con esso tutti i permessi necessari.

### 2) Controllo degli accessi basato su regole (*rule-based*)

Concede o nega l'accesso in base a una serie di **regole** prestabilite, valide per tutti. Ad esempio, con le politiche di accesso condizionato di **Microsoft Entra ID** (vedi anche il [[Autenticazione#📍 5) Un luogo in cui ti trovi|fattore di localizzazione]]) si può consentire l'accesso solo da determinati Paesi.

> [!info]- Cos'è Microsoft Entra ID
> **Microsoft Entra ID** è il servizio di Microsoft per la **gestione delle identità e degli accessi** nel cloud. Fino al 2023 si chiamava **Azure Active Directory** (Azure AD): in pratica è "l'Active Directory del cloud".
> È quello che entra in gioco ogni volta che accedi a Microsoft 365, Teams o Outlook con l'account di lavoro. Si occupa di:
> - **autenticazione**, compresa l'MFA (ad esempio con Microsoft Authenticator);
> - **Single Sign-On** (SSO): un solo login per accedere a tante applicazioni diverse;
> - **accesso condizionato**: regole del tipo "se l'accesso arriva da un Paese insolito o da un dispositivo non aziendale, chiedi l'MFA oppure blocca".
>
> Il suo concorrente più noto è **Okta**. È il buttafuori digitale con la lista degli invitati di tutta l'azienda. 📋

### 3) Controllo degli accessi basato sugli attributi (ABAC) 🥎🥎👀

L'*Attribute-Based Access Control* prende le decisioni in base alle **caratteristiche** (attributi) dell'**utente**, della **risorsa** e dell'**ambiente**. Permette di definire criteri molto specifici e dettagliati: ad esempio, consentire l'accesso solo se l'utente fa parte del gruppo "Finanza", usa un dispositivo aziendale gestito e si trova in Italia durante l'orario di lavoro.

Per questo l'ABAC è alla base di molte implementazioni **Zero Trust**.

> [!info]- Cos'è lo Zero Trust
> **Zero Trust** è un modello di sicurezza riassunto dal motto "**non fidarti mai, verifica sempre**" (*never trust, always verify*).
> Nel modello tradizionale, chi si trovava **dentro** la rete aziendale era considerato affidabile, come in un castello: superato il fossato, potevi girare liberamente. Lo Zero Trust elimina questa fiducia automatica: **ogni richiesta di accesso** viene verificata, ogni volta, in base a chi sei, da quale dispositivo ti colleghi, da dove e cosa stai cercando di fare, e ottieni solo il minimo indispensabile.
> È proprio il tipo di controllo dettagliato che l'ABAC rende possibile. Il corso lo approfondirà più avanti. 🏰❌

### 4) Controllo degli accessi discrezionale (DAC) 🦆

Con il *Discretionary Access Control* è il **proprietario** di una risorsa a decidere, a sua discrezione, a chi concederne l'accesso. È così, ad esempio, che funziona **Google Drive** quando condividi un documento.

![[Pasted image 20261209161254.png|160]]

### 5) Controllo degli accessi obbligatorio (MAC) 🍔

Con il *Mandatory Access Control* l'accesso viene imposto dal **sistema** in base a **etichette di classificazione**, e né il proprietario né l'utente possono cambiarle. È usato soprattutto in ambienti **militari e governativi**, dove i dati hanno diversi livelli di classificazione (riservato, segreto, top secret) e gli utenti possono accedervi solo se hanno un **livello di autorizzazione** (*clearance*) **pari o superiore**.

![[Pasted image 20261209161559.png|152]]

> [!tip] MAC, MAC e MAC
> Occhio alle sigle: in informatica **MAC** può voler dire *Mandatory Access Control*, *MAC address* (l'indirizzo fisico della scheda di rete, vedi [[Protocollo ARP|ARP]] e [[Spoofing|spoofing]]) o *Message Authentication Code*. Il contesto fa tutta la differenza.
> Curiosità: un esempio di MAC fuori dall'ambito militare è **SELinux**, attivo di default su distribuzioni Linux come Red Hat e AlmaLinux.

## 🫢 Errori di autorizzazione

Gli errori di autorizzazione sono tra le principali cause delle violazioni più gravi. Nella **OWASP Top 10**, la classifica dei rischi più critici per le applicazioni web, il **controllo degli accessi non funzionante** (*Broken Access Control*) è al **primo posto dal 2021** (nel 2017 era quinto), e lo è rimasto anche nell'edizione 2025.

> [!example]- Il caso Optus
> ==A **settembre 2022** (non 2023)== **Optus**, uno dei principali operatori telefonici australiani, ha subito una violazione che ha esposto i dati personali di quasi **10 milioni** di clienti attuali ed ex, circa un terzo della popolazione australiana. Per oltre 2 milioni di persone sono finiti online anche i numeri dei documenti d'identità.
> La causa? Un **errore nel codice del controllo degli accessi**, introdotto da uno sviluppatore nel 2018, aveva lasciato esposta su Internet un'**API** inutilizzata ma ancora attiva. L'errore era stato corretto sul dominio principale, ma non su quello secondario. L'attaccante ha potuto interrogare l'API per giorni e farsi restituire i dati dei clienti uno dopo l'altro.
> Niente attacco sofisticato, insomma: una porta sul retro dimenticata aperta per quattro anni. 🚪

Per approfondire OWASP: [sito ufficiale della OWASP Top 10](https://owasp.org/Top10/) oppure la [nota su OWASP nel vault "TA - Sistemistica"](obsidian://open?vault=TA%20-%20Sistemistica&file=Documentazione%20%F0%9F%93%96%2F%F0%9F%A6%B8%F0%9F%8F%BB%E2%80%8D%E2%99%82%EF%B8%8FOWASP).

---

## APPUNTI

