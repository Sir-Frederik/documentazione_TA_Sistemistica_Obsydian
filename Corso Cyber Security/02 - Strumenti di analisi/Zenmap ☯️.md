---
tags:
  - strumenti
fonte: YouTube
---

## ☯️ Cos'è Zenmap

> [!note] Definizione
> **Zenmap** è l'interfaccia grafica di **Nmap**, uno strumento di ==scansione della rete== che permette di capire quali [[Porte di rete|porte]] sono aperte e quali servizi sono in ascolto su una macchina. È lo strumento tipico della fase di [[1) Scansione|scansione]].

> [!tip] Attivo vs passivo
> ==**Zenmap** è uno **strumento attivo** (esplora e interroga), mentre [[Wireshark 🦈|Wireshark]] è uno **strumento passivo** (ascolta e analizza).==

## 🔌 TCP Connect Scan

Una delle scansioni possibili è la **[[Protocollo TCP|TCP]] Connect Scan**: è una scansione completa, in cui viene portato a termine il **3-way handshake** e si instaura davvero la connessione.

Per prima cosa **verifica** che il server sia raggiungibile con il comando `ping`. Poi, per fare la Connect Scan, su Zenmap si digita:

```
nmap -sT <IPv4>
```

Per analizzare una porta specifica, invece:

```
nmap -sT -p <PORTA> <IPv4>
```
