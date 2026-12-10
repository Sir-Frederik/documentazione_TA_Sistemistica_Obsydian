---
tags:
  - reti
  - protocolli
fonte: YouTube
---

## 🤝 Protocollo TCP

Il **Transmission Control Protocol (TCP)** ==è un protocollo di rete a pacchetto di livello di trasporto fondamentale per il funzionamento di Internet==. Esso trasforma il servizio di base e "instabile" del protocollo IP in una comunicazione totalmente **affidabile e orientata alla connessione** tra mittente e destinatario.

È più **lento** rispetto all'[[Protocollo UDP|UDP]], ma è molto più **affidabile**.
![[Pasted image 20260521165853.png]]
Si trova nel livello di [[Modello ISO - OSI|trasporto]] del modello ISO/OSI.
Questo protocollo prima di comunicare vuole essere ==sicuro che dall'altra parte ci sia qualcuno pronto a ricevere== la comunicazione.
Di conseguenza effettua il **3-Way Handshake**.
### 3-Way Handshake
La "*stretta di mano a 3 vie*" avviene prima di scambiare dati. Il client e il server stabiliscono una connessione tramite ==tre passaggi== (invio del pacchetto **SYN**, risposta **SYN-ACK**, e conferma finale **ACK**).

![[Pasted image 20260525122427.png]]

Il client invia un pacchetto **SYN**, il destinatario risponde con un **SYN-ACK** confermando di essere pronto, il client conferma con un **ACK** e da lì parte la comunicazione vera e propria. Un po' come al telefono: "Pronto?", "Sì, ti sento", "Perfetto, allora ti dico". 📞

### Struttura del pacchetto

![[Pasted image 20260525122950.png]]

Il protocollo TCP si appoggia sull'[[Protocollo IP|IP]].
Oltre alle informazioni del protocollo IP, ci sono la **source port** e la **destination port** (vedi [[Porte di rete]]) e i **TCP flags 🏴**, che segnalano lo scopo del pacchetto: tra questi ci sono proprio **SYN** e **ACK**.

==Per vederli all'opera si può **generare** traffico TCP con [[Zenmap ☯️|Zenmap]] e **osservarlo** con [[Wireshark 🦈|Wireshark]]: Zenmap crea le connessioni, ma è Wireshark che mostra i flag dei singoli pacchetti.==

Per prima cosa **verifica** che il server sia raggiungibile con il comando `ping`. Poi, per fare la **Connect Scan**, su Zenmap si digita:
```
nmap -sT <IPv4>
```
Intanto mettiti in ascolto con [[Wireshark 🦈|Wireshark]] sulla rete desiderata e filtra con `tcp`, oppure con `http` (che si basa comunque su TCP).

![[Pasted image 20260525151447.png]]

Cliccando su un pacchetto, se ne vedono tutte le informazioni:

![[Pasted image 20260525151733.png]]
