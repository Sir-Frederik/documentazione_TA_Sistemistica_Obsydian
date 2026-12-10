---
tags:
  - pentest
fonte: YouTube
---

## 🚩 Cos'è una CTF

> [!note] Definizione
> ==Una **CTF** (*Capture The Flag*, non "Catch") è una **competizione** o un **esercizio** di sicurezza informatica in cui i partecipanti, da soli o in squadra, devono trovare e sfruttare le vulnerabilità di un sistema per recuperare delle "bandierine" (*flag*), cioè stringhe di testo nascoste. Non è quindi un tipo di attacco, ma un modo per allenarsi ad attaccare (e difendere) in un ambiente legale.==

Le fasi e la loro difficoltà tipica:

1. **[[1) Scansione]]**: facile
2. **[[2) Enumerazione]]**: facile
3. **[[3) Exploitation]]**: media
4. **[[4) Privilege Escalation]]**: difficile
5. **Post exploitation** (opzionale): media

## 🗺️ Lo scenario tipico

C'è una **macchina attaccante** e una **rete interna bersaglio**, collegata a una macchina.

La macchina bersaglio espone un **indirizzo IP pubblico**, a cui puntare, e ha un **indirizzo IP privato**. Questa macchina potrebbe essere collegata anche ad altre reti interne. Il più delle volte, però, l'attacco si ferma alla macchina principale, e attaccare le reti interne ([[Pivoting|pivoting]]) non è richiesto.

![[Pasted image 20260521164428.png]]
