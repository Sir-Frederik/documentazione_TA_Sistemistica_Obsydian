---
tags:
  - cybersecurity
  - SOC
  - firewall
  - protezione
  - corso-soc-junior
  - udemy
corso: SOC Analyst Junior
fonte: Udemy
---

## 🔥 Cos'è un firewall

> [!note] Definizione
> Il **firewall** è il componente principale della **difesa perimetrale**. Si dice "perimetrale" perché è posto **a monte** del perimetro che deve proteggere.

Fa parte dei [[Device e software di protezione]].

## 📍 Dove si trova

- **Firewall perimetrale:** posto tra la rete interna e la **WAN** (Internet), si interfaccia con l'esterno e **filtra il traffico** in entrata e in uscita.
- **Firewall interno alla LAN:** può avere anche il compito di **segmentare** la rete, cioè dividerla in sottoreti (vedi il riquadro sulle subnet nella nota [[SIEM - Security Information and Event Management|SIEM]]) e proteggerle una dall'altra.

## ⚙️ Come funziona

Il firewall ==analizza i **pacchetti** in entrata e in uscita: quelli tradizionali guardano soprattutto le **intestazioni** (IP sorgente e destinazione, porte, protocollo, stato della connessione), mentre i firewall di nuova generazione (**NGFW**) possono ispezionare anche il **contenuto** dei pacchetti (*deep packet inspection*).==

Lavora sulla base di **regole preconfigurate**, un po' come quelle del [[SIEM - Security Information and Event Management|SIEM]]: quando un pacchetto corrisponde a una regola (*match*), viene applicata l'azione prevista, ad esempio consentire o bloccare.

> [!tip] L'analogia
> Il firewall è come una **dogana**: controlla chi entra e chi esce, e se trova qualcosa di malevolo o che non rientra nelle regole, lo blocca. Passaporto e [[Porte di rete|porta]], prego. 🛂

## 🏰 La DMZ

Il firewall può gestire anche la **DMZ** (Dzona Mde Zmilitarizzata 😵‍💫, ovvero *DeMilitarized Zone*, zona demilitarizzata).

> [!warning] Cos'è davvero la DMZ
> ==La DMZ **non** è la rete più protetta e riservata: è una rete "di mezzo", separata sia da Internet sia dalla rete interna, che ospita i servizi che **devono essere raggiungibili dall'esterno** (server web, server di posta, DNS pubblici, ecc.). Se uno di questi server viene compromesso, l'attaccante resta confinato nella DMZ e non arriva direttamente alla LAN interna, dove stanno invece i dati riservati.==
> È come la sala d'attesa di uno studio: gli ospiti entrano lì, ma non nell'archivio. 🛋️

## 📄 Esempio di log

```
Firewall Deny:
<189>Apr  8 15:53:15 172.1.8.250 <189>logver=600050268 timestamp=1586181195
tz="UTC+2:00" devname="IPSEXT" date=2020-04-08 time=15:53:15 logid="0000003413"
type="traffic" subtype="forward" level="notice" srcip=10.11.60.13 srcport=51821
srcintf="ssl.Vpn" dstip=23.77.210.216 dstport=80 action="deny" service="HTTP" duration=0
sentbyte=0 rcvdbyte=0 sentpkt=0 crlevel="high"
```

Questo è un log grezzo 🦍 di un firewall ==**FortiGate** (Fortinet)==, che analizzeremo nell'ultimo modulo, quello dedicato agli incidenti.

Le informazioni che ci dà:

- **timestamp**, **data** e **ora** dell'evento;
- **devname**: il nome del dispositivo che ha generato il log;
- **logid**: l'ID dell'evento, che dipende da come il firewall classifica i log;
- **type** e **subtype**: il tipo di traffico;
- **srcip** e **srcport**: IP e porta sorgente;
- **srcintf="ssl.Vpn"**: l'interfaccia da cui è arrivato il traffico, che ci fa capire che si tratta di traffico proveniente dalla **VPN SSL**;
- **dstip**, **dstport** e **service**: IP, porta e protocollo di destinazione (porta 80, HTTP);
- **action="deny"**: l'azione applicata, in questo caso il traffico è stato **bloccato**.

> [!info] E quel `<189>` all'inizio?
> È il campo **PRI** del protocollo **Syslog** (quello che arriva al SIEM sulla porta 514). Codifica due informazioni: la *facility* (la "categoria" della sorgente) e la *severity*. 189 = 23 × 8 + 5, cioè facility 23 (*local7*) e severity 5 (*notice*), che infatti torna con `level="notice"`.

In pratica, è tutto ciò che il firewall registra. Una volta inviato al SIEM, queste informazioni vengono estratte e riportate in forma **normalizzata** 🎩.

## 🔗 Collegamenti

- [[Device e software di protezione]]
- [[SIEM - Security Information and Event Management]]
- [[Porte di rete]]

---

## APPUNTI

