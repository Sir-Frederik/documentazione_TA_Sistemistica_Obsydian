---
tags:
  - reti
  - protocolli
fonte: YouTube
---

## 🔗 Protocollo ARP

L'**Address Resolution Protocol (ARP)** ==è un protocollo fondamentale di rete utilizzato per mappare un indirizzo IP logico su un indirizzo MAC fisico==. Permette ai dispositivi in una rete locale (LAN) di comunicare traducendo gli indirizzi IP a livello di rete in indirizzi MAC a livello di collegamento dati.
![[Pasted image 20260521165853.png]]
Si trova a cavallo tra il livello [[Modello ISO - OSI|Data Link]] e il livello di [[Modello ISO - OSI|Rete]].

![[Screenshot 2026-04-02 170131.png]]

Nell'esempio ci sono tre macchine collegate a una rete locale, ognuna con il proprio IP e il proprio MAC. La prima fa una **ARP Request**: chiede **chi abbia** l'IP *158.108.2.4*, e per farlo invia la richiesta in **broadcast** a tutti. Solo il computer con quell'IP risponde, con una **ARP Reply** che contiene il proprio indirizzo MAC.
Da questo momento i due pc ==possono comunicare direttamente.==

### 💻 Comandi utili su Windows

Dal prompt dei comandi aperto come amministratore, questo comando **svuota la cache ARP**:
```
netsh interface ip delete arpcache
```
Questo invece mostra **tutta la cache ARP**, cioè la tabella delle associazioni IP ↔ MAC che il PC conosce:
```
arp -a
```

==Attenzione: questa tabella non corrisponde a ciò che si vede in *Pannello di controllo → Connessioni di rete*, che mostra invece le schede di rete del PC. `arp -a` mostra gli **altri dispositivi** con cui il PC ha comunicato di recente sulla rete locale.==

### 🦈 Vederlo con Wireshark

Mettiti in ascolto con [[Wireshark 🦈|Wireshark]] sull'interfaccia di rete giusta, poi digita (con un IP reale della tua rete):
```
ping <IPv4>
```
Su Wireshark filtra per `arp` e vedrai le richieste in broadcast. Ad esempio:
![[Pasted image 20260525114307.png]]
