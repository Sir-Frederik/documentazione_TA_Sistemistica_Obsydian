---
tags:
  - cybersecurity
  - SOC
  - CERT
  - CSIRT
  - corso-soc-junior
  - udemy
corso: SOC Analyst Junior
fonte: Udemy
---

## 🚒 Cos'è il CERT

> [!note] Definizione
> Il **CERT** (*Computer Emergency Response Team*), cioè la squadra per le emergenze informatiche, è il team che viene ingaggiato per **rispondere agli incidenti informatici**.

Nell'ottica del corso, può essere visto come la parte di **secondo e terzo livello** del SOC (vedi [[l'Analista SOC]]).

È il team **più variegato**, perché riunisce personale con diverse specializzazioni:

- amministratori di sistemi e di rete;
- analisti forensi;
- analisti di sicurezza informatica;
- ecc.

Insomma, i pompieri dell'informatica: quando suona l'allarme vero, arrivano loro. 🧯

## 📋 Compiti principali

Quando viene ingaggiato, il CERT si occupa principalmente di:

- **risposta agli incidenti**;
- **ricerca attiva di anomalie** (*threat hunting*);
- **pubblicazione di bollettini di sicurezza informatica**.

## 🇮🇹 Il caso italiano: CSIRT Italia

==In Italia il riferimento nazionale è **CSIRT Italia**, che fa parte dell'**ACN** (*Agenzia per la Cybersicurezza Nazionale*) e dal 2020 ha preso il posto dei precedenti CERT nazionali (CERT-N e CERT-PA).== Pubblica bollettini di sicurezza, avvisi su minacce e vulnerabilità, campagne di phishing e altro.

> [!tip] Dove trovare i bollettini
> - **CSIRT Italia** (`csirt.gov.it`): alert e bollettini su vulnerabilità e minacce in corso;
> - **CERT-AgID** (`cert-agid.gov.it`): il CERT dell'Agenzia per l'Italia Digitale, pubblica ogni settimana un riepilogo delle campagne di phishing e malware rilevate in Italia, con i relativi indicatori di compromissione (IoC);
> - **ACN**: pubblica ogni mese un *Operational Summary* con l'andamento della minaccia cyber in Italia.

## 🤔 CERT, CSIRT e SOC: che differenza c'è?

Nel corso il CSIRT viene presentato come "il CERT unito al SOC", cioè l'unione di monitoraggio, analisi, triage e risposta agli incidenti.

> [!info] Facciamo chiarezza
> ==**CERT** e **CSIRT** (*Computer Security Incident Response Team*) sono in pratica **sinonimi**: indicano entrambi il team di risposta agli incidenti. "CERT" è il nome storico (oggi un marchio registrato della Carnegie Mellon University), "CSIRT" è il termine generico usato oggi, ad esempio nelle normative europee come la NIS2.==
>
> La differenza vera è tra **SOC** e **CSIRT/CERT**:
> - il **SOC** si concentra sul **monitoraggio continuo** e sul **rilevamento** (occhi sempre aperti, 24/7);
> - il **CSIRT/CERT** si concentra sulla **risposta agli incidenti** (interviene quando qualcosa è successo davvero).
>
> Come siano organizzati dipende dall'azienda: a volte il CSIRT è una squadra **dentro** il SOC (corrisponde ai livelli 2 e 3), a volte è un team **separato** che lavora a stretto contatto con il SOC. In entrambi i casi, il SOC rileva e il CSIRT risponde.

## 🔗 Collegamenti

- [[SOC - Security Operations Center]]
- [[l'Analista SOC]]

---

## APPUNTI

