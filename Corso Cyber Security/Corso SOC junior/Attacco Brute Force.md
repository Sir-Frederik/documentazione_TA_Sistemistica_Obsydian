---
tags:
  - cybersecurity
  - attacchi
  - brute-force
  - corso-soc-junior
---

## 🔨 Cos'è un attacco brute force

> [!note] Definizione
> Un **attacco brute force** ("a forza bruta") è un attacco in cui l'attaccante prova **in modo sistematico e automatizzato** moltissime combinazioni di credenziali (o chiavi), finché non trova quella giusta.

Niente astuzia, solo tentativi su tentativi: è il ladro che prova tutte le chiavi del mazzo, una alla volta, ma a velocità di computer. 🔑

## 🎯 Bersagli tipici

Qualsiasi servizio che richiede un login, in particolare quelli esposti su Internet: [[Protocollo RDP|RDP]], SSH, FTP, pannelli web di amministrazione, caselle email, VPN.

## 🧪 Varianti principali

- **Brute force "puro":** prova tutte le combinazioni possibili di caratteri;
- **Dictionary attack:** usa liste di password comuni o già trapelate;
- **Credential stuffing:** riusa coppie username/password rubate da altri siti;
- **Password spraying:** prova poche password molto diffuse su tantissimi account, per non far scattare il blocco dopo troppi tentativi.

## 👀 Come lo vede il SOC

Nei log appare tipicamente come una **raffica di login falliti** dallo stesso IP (o da pochi IP) in poco tempo, a volte seguita da un login riuscito, che è il segnale più preoccupante. Il [[SIEM - Security Information and Event Management|SIEM]] può avere regole apposite per rilevarlo.

## 🛡️ Contromisure

- password robuste e **MFA**;
- **blocco dell'account** dopo N tentativi falliti;
- **non esporre** servizi come RDP direttamente su Internet;
- blocco degli IP sorgente tramite **firewall** (vedi [[l'Analista SOC#2️⃣ Tier 2: analisi e risposta agli incidenti|esempio nella nota sull'analista SOC]]).

> [!todo] Da approfondire
> Argomento che verrà approfondito più avanti nel corso.

## 🔗 Collegamenti

- [[SOC - Security Operations Center]]
- [[l'Analista SOC]]
- [[Protocollo RDP]]
