---
tags:
  - difesa
corso: SOC Analyst Junior
fonte: Udemy
---

*🎤Honeypot, honeypot  Oh, honey, honey, honey, Honeypot, honeypot (pop). bobom, bom, bom.. 🎶*
## 🍯 Cos'è un honeypot

> [!note] Definizione
> Un **honeypot** ("barattolo di miele") è un sistema o un componente hardware/software che funziona come **esca** o **trappola** per gli attaccanti.

Di solito presenta delle **vulnerabilità** (volute) ed è **ben isolato** dalle altre reti e dalle altre macchine. Viene usato come tranello: si rende appetibile l'accesso a un sistema facendo credere che sia vulnerabile e, una volta che l'attaccante è dentro, si studia **cosa cerca** e **cosa vuole sfruttare**.

Oggi è molto difficile risalire all'identità degli attaccanti, che sono quasi sempre **anonimi**: per questo lo scopo principale dell'honeypot non è tanto scoprire *chi* attacca, ma capire **come si muove** all'interno di un sistema vulnerabile. Le mosche arrivano per il miele, e noi prendiamo appunti. 🪰📝

> [!tip] Un bonus per il SOC
> Su un honeypot non c'è nessun utente né servizio legittimo, quindi **qualsiasi accesso è sospetto per definizione**. Questo lo rende anche un ottimo sistema di allarme, con pochissimi falsi positivi.

## 🧰 Alcuni tipi di honeypot

Gli strumenti presentati nel corso, divisi per tipologia.

### 🔐 SSH honeypot

- **Kippo**: <https://github.com/desaster/kippo>
- **Cowrie**: <https://github.com/cowrie/cowrie>

Kippo e Cowrie sono ottimi per osservare gli attacchi di [[Attacco Brute Force|brute force]] su SSH: registrano i tentativi di login e, una volta "dentro", tutti i comandi digitati dall'attaccante.

### 🌐 HTTP honeypot

- **Glastopf**: <https://github.com/mushorg/glastopf>
- **Nodepot**: <https://github.com/schmalle/Nodepot>
- **Google Hack Honeypot**: <http://ghh.sourceforge.net/>

### 📝 WordPress honeypot

- **Formidable Honeypot**: <https://es.wordpress.org/plugins/formidable-honeypot/>
- **Blackhole for Bad Bots**: <https://es.wordpress.org/plugins/blackhole-bad-bots/>
- **Wordpot**: <https://github.com/gbrindisi/wordpot>

Non funzionano tutti allo stesso modo. **Wordpot** è un vero honeypot che **simula** un sito WordPress. **Formidable Honeypot** e **Blackhole for Bad Bots** invece sono **plugin** da installare su un sito WordPress reale: inseriscono delle trappole nascoste (un campo invisibile nei moduli, un link che solo i bot seguono) per individuare e bloccare bot e spam.

### 🗄️ Database honeypot

- **ElasticHoney**: <https://github.com/jordan-wright/elastichoney>
- **MongoDB-HoneyProxy**: <https://github.com/Plazmaz/MongoDB-HoneyProxy>

### 📧 Email honeypot

- **Honeymail**: <https://github.com/sec51/honeymail>
- **Mailoney**: <https://github.com/awhitehatter/mailoney>
- **SpamHAT**: <https://github.com/miguelraulb/spamhat>

> [!abstract] Aggiornamento 2026
> Diversi di questi progetti non sono più mantenuti. **Kippo** è stato di fatto sostituito da **Cowrie**, che nasce proprio come sua evoluzione ed è ancora attivo. **Glastopf** è stato abbandonato dai suoi stessi autori in favore di **SNARE/TANNER**. Per chi vuole provare più honeypot insieme senza installarli uno a uno, oggi c'è **T-Pot** di Deutsche Telekom, una piattaforma che ne raccoglie decine (Cowrie compreso) con una dashboard già pronta.

---

## APPUNTI

