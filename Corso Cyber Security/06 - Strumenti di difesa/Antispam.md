---
tags:
  - difesa
corso: SOC Analyst Junior
fonte: Udemy
---

## 📧 Cos'è un antispam

> [!note] Definizione
> L'**antispam** è un software progettato per **analizzare e filtrare le email**, bloccando le potenziali minacce prima che arrivino nella casella dell'utente. Fa parte dei [[Device e software di protezione]].

## ⚙️ Come funziona

**Analisi del contenuto.** Esamina le email per individuare contenuti sospetti, come **allegati dannosi** e **link di phishing**. L'obiettivo principale è proteggere gli utenti da malware e spam malevolo.

**Analisi del mittente.** Controlla il mittente per rilevare eventuali tentativi di **spoofing**, la tecnica con cui il mittente viene camuffato per ingannare il destinatario (ad esempio un'email che sembra arrivare dalla tua banca, ma non è così).

**Regole di filtraggio.** Come molti sistemi di protezione, l'antispam lavora con **regole preconfigurate**. Gli amministratori possono inoltre definire **blacklist** (mittenti o domini sempre bloccati) e **whitelist** (mittenti sempre consentiti) per affinare il filtro.

**Segnalazione da parte degli utenti.** Se un'email con un allegato malevolo sfugge al filtro, l'utente può **segnalarla** al sistema, così che in futuro venga riconosciuta e bloccata. Anche gli utenti, insomma, fanno parte della difesa. 🙋

> [!info] SPF, DKIM e DMARC
> Per smascherare lo spoofing, gli antispam si appoggiano a tre controlli standard sul dominio del mittente:
> - **SPF**: verifica che il server che ha inviato l'email sia autorizzato a farlo per quel dominio;
> - **DKIM**: verifica una **firma digitale** che garantisce che l'email non sia stata alterata;
> - **DMARC**: dice al server di destinazione cosa fare se SPF o DKIM falliscono (accettare, mettere in quarantena o rifiutare).

> [!summary] In sintesi
> L'antispam è essenziale per la sicurezza delle comunicazioni via email, perché protegge gli utenti da messaggi indesiderati e potenzialmente dannosi. E dato che l'email è ancora la porta d'ingresso preferita dagli attaccanti, è un portiere che non va mai in ferie. 📬

---

## APPUNTI

