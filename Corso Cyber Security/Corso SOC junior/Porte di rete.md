---
tags:
  - networking
  - porte
  - cybersecurity
---

## 🚪 Cos'è una porta

> [!note] Definizione
> Una **porta** è un numero che identifica uno specifico **servizio o applicazione** in esecuzione su un dispositivo di rete. L'indirizzo IP individua *il dispositivo*, la porta individua *il servizio* su quel dispositivo.

L'analogia classica: l'**indirizzo IP** è l'indirizzo del palazzo, la **porta** è il numero dell'interno. Il postino arriva al palazzo giusto, ma deve sapere anche a quale appartamento consegnare. 🏢

La combinazione **IP + porta** (es. `192.168.1.10:443`) identifica in modo univoco un punto di comunicazione, detto **socket**.

## 🔢 Numerazione

Le porte vanno da **0 a 65535** e sono divise in tre fasce:

- **0 – 1023, porte "well-known":** riservate ai servizi standard (HTTP, SSH, DNS…);
- **1024 – 49151, porte registrate:** usate da applicazioni specifiche;
- **49152 – 65535, porte dinamiche:** assegnate temporaneamente, ad esempio lato client quando apri una connessione.

Le porte esistono sia per [[Protocollo TCP|TCP]] che per [[Protocollo UDP|UDP]]: la porta 53 TCP e la porta 53 UDP sono, tecnicamente, due porte diverse.

## 📌 Alcune porte da conoscere

- **22**: SSH
- **25**: SMTP (posta in uscita)
- **53**: DNS
- **80**: HTTP
- **443**: HTTPS
- **514**: Syslog (invio dei log, ad esempio verso il [[SIEM - Security Information and Event Management|SIEM]])
- **3389**: [[Protocollo RDP|RDP]]

## 🔐 Porte e sicurezza

Lo stato di una porta può essere:

- **aperta**: c'è un servizio in ascolto che accetta connessioni;
- **chiusa**: raggiungibile, ma nessun servizio è in ascolto;
- **filtrata**: un firewall blocca il traffico, quindi non si sa cosa ci sia dietro.

Ogni porta aperta è una **potenziale porta d'ingresso** per un attaccante: per questo le porte non necessarie vanno chiuse, e quelle necessarie vanno esposte solo a chi deve davvero usarle. Gli attaccanti (e i difensori) individuano le porte aperte tramite il **port scanning**, ad esempio con lo strumento **Nmap**.

> [!example] Collegamento al corso
> Vedi l'esempio della porta RDP esposta in [[SOC - Security Operations Center]].

## 🔗 Collegamenti

- [[Protocollo TCP]]
- [[Protocollo UDP]]
- [[Protocollo RDP]]
- [[SIEM - Security Information and Event Management]]
