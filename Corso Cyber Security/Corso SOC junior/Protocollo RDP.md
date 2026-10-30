---
tags:
  - networking
  - protocolli
  - cybersecurity
  - RDP
---

## 🖥️ Cos'è RDP

> [!note] Definizione
> **RDP** (*Remote Desktop Protocol*) è un **protocollo** proprietario sviluppato da **Microsoft** che permette di collegarsi a un computer remoto e usarlo come se ci si trovasse davanti: si vede il suo desktop e lo si controlla con mouse e tastiera.

Il client più comune è **Connessione Desktop remoto** di Windows (`mstsc.exe`), ma esistono client anche per Linux, macOS, Android e iOS.

## 🔌 Porta e trasporto

- **Porta predefinita:** **3389**
- **Trasporto:** principalmente [[Protocollo TCP|TCP]] 3389; dalle versioni più recenti può usare anche [[Protocollo UDP|UDP]] 3389 per migliorare le prestazioni (ad esempio con video e animazioni).

## ⚙️ Come funziona, in breve

1. Il client si connette al server sulla porta 3389.
2. Viene negoziata la **cifratura** della sessione (oggi tipicamente tramite **TLS**).
3. Con **NLA** (*Network Level Authentication*) l'utente deve autenticarsi **prima** che venga aperta la sessione grafica completa, riducendo l'esposizione del server.
4. Il server invia al client l'immagine dello schermo, il client rimanda input di tastiera e mouse.

Oltre allo schermo, RDP può reindirizzare **appunti, stampanti, unità disco e audio** tra client e server.

## ⚠️ Perché è un bersaglio così ambito

RDP è uno dei servizi più attaccati quando viene esposto su Internet, perché offre all'attaccante l'accesso diretto a una macchina:

- **[[Attacco Brute Force|Brute force]]** e attacchi alle credenziali (vedi [[l'Analista SOC#2️⃣ Tier 2: analisi e risposta agli incidenti|esempio nella nota sull'analista SOC]]);
- **Vulnerabilità** del protocollo, la più famosa è **BlueKeep** (CVE-2019-0708), sfruttabile senza autenticazione;
- È spesso usato come **punto di accesso iniziale** negli attacchi **ransomware**.

> [!tip] Buone pratiche
> - **Non esporre** RDP direttamente su Internet: usare una **VPN** o un **RD Gateway**;
> - abilitare **NLA** e la **MFA**;
> - impostare il **blocco dell'account** dopo un certo numero di tentativi falliti;
> - limitare gli accessi tramite **firewall** solo agli IP autorizzati;
> - tenere i sistemi **aggiornati**.
>
> Cambiare la porta da 3389 a un'altra aiuta poco: gli scanner la trovano lo stesso. È come spostare lo zerbino con la chiave sotto un vaso. 🪴

## 🔗 Collegamenti

- [[SOC - Security Operations Center]] (esempio della porta RDP esposta)
- [[l'Analista SOC]]
- [[Protocollo TCP]]
- [[Protocollo UDP]]
- [[Attacco Brute Force]]
