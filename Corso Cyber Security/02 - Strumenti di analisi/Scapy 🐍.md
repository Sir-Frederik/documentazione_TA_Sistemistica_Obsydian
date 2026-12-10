---
tags:
  - strumenti
fonte: YouTube
---

## 🐍 Cos'è Scapy

> [!note] Definizione
> **Scapy** è un ==modulo Python== per la ==**manipolazione** dei pacchetti di rete==. Opera sia a **livello 2** che a **livello 3** del [[Modello ISO - OSI|modello OSI]] e permette di costruire, inviare, ricevere e analizzare pacchetti su misura (*packet crafting*).

## 🧱 Concetto di Layering

Scapy si basa sul concetto di **layering**, cioè di ==sovrapposizione dei livelli del [[Modello ISO - OSI|modello OSI]]==: si costruisce un pacchetto di rete **strato per strato**, esattamente come avviene nella realtà. Come una lasagna, ma con i protocolli. 🍝

In Scapy gli strati si "impilano" con la barra `/`:

```python
pacchetto = Ether() / IP() / TCP() / "payload"
```

Ogni `/` aggiunge un layer sopra il precedente.

**Esempi**:

```python
IP() / ICMP()
```

Significa: _"un pacchetto IP che trasporta dentro un messaggio ICMP"_, cioè esattamente un ping.

```python
IP() / TCP()
```

Un pacchetto IP con dentro TCP: la base di quasi tutto il traffico web.

### I layer corrispondono ai livelli reali

> [!warning] Correzione
> ==In Scapy il livello Ethernet si scrive `Ether()`, non `Ethernet()`; e `ICMP()` appartiene al **livello 3**, come IP, non al livello 4.==

|Layer Scapy|Livello di rete|
|---|---|
|`Ether()`|Livello 2 (Data Link)|
|`IP()` / `ICMP()`|Livello 3 (Network)|
|`TCP()` / `UDP()`|Livello 4 (Transport)|
|`"testo"` / `Raw()`|Payload / Dati|

## ▶️ Avvio

Per usarlo, ==avvia Python== e importa il modulo:
```python
from scapy.all import *
```

==Da quel momento tutte le funzioni di Scapy sono disponibili nel prompt di Python. In alternativa si può avviare direttamente la console interattiva di Scapy, digitando `scapy` nel terminale.== Per uscire scrivi:
``` python
exit()
```

## 📤 Invio del pacchetto ICMP
### Invio di  un messaggio
In Scapy, `ICMP` è una classe che rappresenta il [[Protocollo ICMP]] (lo stesso usato dal comando `ping`).

Non usiamo solo il protocollo ICMP, ma anche quello IP, impilati uno sull'altro (vedi il layering). Facciamo un *esempio* in cui inviamo un pacchetto al **localhost** con **payload** "*Ciao Mondo*":

``` python
send(IP(dst="127.0.0.1") / ICMP() / "Ciao Mondo")
```
Ecco come lo vediamo su [[Wireshark 🦈|Wireshark]] in ascolto sull'interfaccia "*loopback*":
![[Pasted image 20260525164502.png]]

#### Specifiche del tipo
Ora modifichiamo il [[Protocollo ICMP#Tipi di messaggio principali|Tipo]] dei messaggi ICMP. Per **default**, come abbiamo fatto prima, c'è il *tipo 8*, "Echo Request".

Inviamo il tipo **3** (*Destination Unreachable*) e mettiamo come ==source== un ==IP che non esiste== ([[Spoofing|IP spoofing]]) per vedere come possiamo manipolare il pacchetto (**packet crafting**) falsificando un ip e inviando manualmente un messaggio (tipo 3) che normalmente viene generato in automatico da un router.

``` python
send(IP(src="192.168.1.10", dst="127.0.0.1") / ICMP(type=3) / "Come Stai?")
```
![[Pasted image 20260526120833.png]]
![[Pasted image 20260526120749.png]]

## 📥 Ricezione dei messaggi
Useremo 3 metodi messi a disposizione da Scapy, ognuno in grado di gestire [[Modello ISO - OSI|Livelli]] diversi.
- **`sr()`**: permette di ==**inviare e ricevere**== pacchetti di **livello 3**;
- **`sr1()`**: ==invia== un pacchetto di **livello 3** e ==restituisce solo la **prima** risposta== ricevuta;
- **`srp()`**: permette di ==**inviare e ricevere**== pacchetti di **livello 2**.

> [!tip] Per ricordarli
> `sr` sta per *send/receive*, `1` per "una sola risposta" e `p` per i pacchetti di livello 2.
#### sr1()
Vogliamo ottenere un solo pacchetto di risposta.
Definiamolo con  una **variabile**:
``` python
pacchettoICMP = sr1(IP(dst="127.0.0.1")/ICMP())
```
Non c'è bisogno di scrivere il `type` in questo caso.
Mandiamo un **ICMP Echo Request** (==`type 8`==) e, se la macchina di destinazione può ricevere questo tipo di pacchetti, ci aspettiamo che risponda con un **ICMP Echo Reply** (==`type 0`==), che ==cercheremo di catturare== con il metodo **sr1()**. (==I due tipi erano invertiti: la richiesta è l'8, la risposta lo 0==, vedi [[Protocollo ICMP#Tipi di messaggio principali|tipi ICMP]].)
