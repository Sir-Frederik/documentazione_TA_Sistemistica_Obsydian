---
tags:
  - reti
  - protocolli
fonte: YouTube
---

## 📮 Protocollo UDP

Lo **User Datagram Protocol (UDP)** ==è un protocollo di trasporto di rete== che punta tutto sulla **velocità e sulla leggerezza**, sacrificando l'affidabilità.

A differenza del [[Protocollo TCP|TCP]], l'UDP è un protocollo **non orientato alla connessione** (*connectionless*): invia i dati direttamente al destinatario senza verificare se questo sia online o pronto a riceverli, esattamente come una normale cartolina postale.

Viene utilizzato nei casi in cui perdere qualche pacchetto è meno grave che rallentare, come nello *streaming video*, nelle videochiamate, nei giochi online o nelle richieste DNS.
![[Pasted image 20260521165853.png]]
Si trova nel livello di [[Modello ISO - OSI|trasporto]] del modello ISO/OSI.

L'UDP ==riduce al minimo== le operazioni di gestione per trasmettere i dati il più velocemente possibile:

- **Nessun handshake**: non esiste alcuna fase di sincronizzazione iniziale tra mittente e destinatario.
- **Invio immediato**: i dati vengono impacchettati in blocchi chiamati _datagrammi_ e spediti immediatamente.
- **Nessun riscontro (ACK)**: il mittente non riceve alcuna conferma dell'avvenuta ricezione del messaggio.
- **Nessun controllo dell'ordine**: se i pacchetti arrivano in disordine, l'UDP non li riorganizza e non richiede il rinvio di quelli persi.
  
  

### Struttura del pacchetto

![[Pasted image 20260525123304.png]]
Il protocollo UDP si appoggia sull'[[Protocollo IP|IP]].
