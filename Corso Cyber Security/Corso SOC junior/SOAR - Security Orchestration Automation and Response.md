---
tags:
  - cybersecurity
  - SOC
  - SOAR
  - automazione
  - corso-soc-junior
  - udemy
corso: SOC Analyst Junior
fonte: Udemy
---

## 🤖 Cos'è un SOAR

> [!note] Definizione
> Il **SOAR** (*Security Orchestration, Automation and Response*) è una piattaforma che permette di **orchestrare, automatizzare e rispondere** agli eventi di sicurezza tramite procedure e task (i cosiddetti *playbook*) che la piattaforma esegue in automatico.
> Il suo scopo è **ottimizzare la risposta agli incidenti**.

Se il [[SIEM - Security Information and Event Management|SIEM]] è quello che si accorge del problema, il SOAR è quello che si rimbocca le maniche. 💪

## 💡 Esempi di utilizzo

### Indicatori sconosciuti in un evento malware

C'è un evento malware con degli indicatori (IP di sorgente e destinazione) che non conosciamo. Un SOAR potrebbe, in automatico, controllare la **reputazione** degli IP coinvolti tramite servizi di threat intelligence (es. VirusTotal, AbuseIPDB) e fare un **WHOIS** per sapere a chi sono registrati. Sono due cose diverse: il WHOIS dice *a chi appartiene* un IP o un dominio, la reputazione dice *se è noto per attività malevole*.

### Segnalazione di phishing

1. Un utente riceve un'email sospetta e la segnala aprendo un **ticket**, allegando l'email nel suo **formato originale** (==**.eml** o **.msg**==), così da conservare intestazioni e allegati.
2. Il ticket arriva al SOAR, che è preconfigurato per riconoscere, tramite **parole chiave**, che si tratta di una richiesta di analisi per **phishing**.
3. Il SOAR prende in carico l'email e la **analizza**: link, mittente, intestazioni, allegati, ecc.
4. Se trova **evidenze certe** di phishing, può **rispondere in automatico** all'utente, avvisandolo e dandogli indicazioni su come procedere.

## ⚙️ Configurazione e personalizzazione

La vera difficoltà del SOAR sta nel **configurarlo e mantenerlo**. Ogni SOC può personalizzarlo come vuole e decidere quali automazioni implementare e quali no.

Ad esempio, nel caso del phishing, il SOAR potrebbe limitarsi a **raccogliere le informazioni** sull'email e inviarle all'analista, che poi la analizzerà personalmente.

## ✅ Vantaggi

- **Tempi estremamente ridotti**: questo aiuta a rispettare le **tempistiche contrattuali** di presa in carico (gli SLA) ed evitare di rimetterci economicamente.
- È particolarmente utile quando un SOC lavora **da remoto per diversi clienti**: automatizzare i task ripetitivi fa risparmiare moltissimo lavoro.

## ⚠️ Limiti (secondo il corso, 2020)

- Serve comunque un **occhio umano** per individuare i **falsi positivi** del SOAR.
- Il prezzo sul mercato è **particolarmente oneroso**.

> [!abstract] Aggiornamento 2026: SOAR e intelligenza artificiale
> I costi d'ingresso oggi si sono abbassati: esistono SOAR **open source** (es. *Shuffle*), molte funzioni di automazione sono **incluse nei SIEM** moderni e i tool *low-code* permettono di creare playbook senza dover programmare tutto da zero. L'IA aiuta soprattutto a **scrivere e mantenere** i playbook, che era proprio il punto più faticoso.
> Il quadro però non è tutto roseo: già nel 2024 Gartner indicava costi di manutenzione e difficoltà a giustificare l'acquisto come ostacoli concreti per i SOAR, e nel 2026 i nuovi **"AI SOC agent"** sono considerati ancora una tecnologia **immatura**, al picco delle aspettative. Le piattaforme di fascia alta restano costose, e l'**occhio umano** sui falsi positivi serve ancora. Il robot lavora, ma qualcuno deve controllare il robot. 👀

## 🔗 Collegamenti

- [[SOC - Security Operations Center]]
- [[SIEM - Security Information and Event Management]]
- [[l'Analista SOC]]

---

## APPUNTI

