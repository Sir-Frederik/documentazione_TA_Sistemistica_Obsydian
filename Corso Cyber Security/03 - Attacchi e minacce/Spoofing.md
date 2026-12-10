---
tags:
  - attacchi
fonte: YouTube
---

## 🎭 Cos'è lo spoofing

> [!note] Definizione
> Lo **spoofing** è una tecnica con cui un attaccante **falsifica la propria identità** in rete, ad esempio un indirizzo IP o MAC, per camuffarsi da un altro dispositivo.

### MAC spoofing

Consiste nel **cambiare l'indirizzo MAC** della propria scheda di rete, così da farsi passare per un altro dispositivo della rete locale (ad esempio per aggirare un filtro che autorizza solo certi MAC). Su Windows si può fare con [[Technitium MAC Address Changer|Technitium MAC]].

### IP spoofing

==Qui non si cambia l'indirizzo della scheda di rete: si **falsifica l'indirizzo IP sorgente all'interno dei pacchetti** inviati, così che sembrino arrivare da un altro host.== Un esempio pratico, fatto con il *packet crafting*, è nella nota su [[Scapy 🐍]].

### Altri tipi

- **ARP spoofing**: si inviano risposte [[Protocollo ARP|ARP]] false per associare il proprio MAC all'IP di un altro dispositivo (ad esempio il gateway) e intercettarne il traffico;
- **Email spoofing**: si falsifica il mittente di un'email, tecnica tipica del phishing (vedi [[Antispam]]).

In pratica, è il travestimento di Carnevale della rete. 🎭
