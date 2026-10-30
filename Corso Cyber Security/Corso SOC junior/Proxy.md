---
tags:
  - cybersecurity
  - SOC
  - proxy
  - protezione
  - corso-soc-junior
  - udemy
corso: SOC Analyst Junior
fonte: Udemy
---

## 🌉 Cos'è un proxy

> [!note] Definizione
> Il **proxy** è un server che fa da **intermediario** tra un client e le risorse che il client richiede, ad esempio i siti web. In questo modo si **disaccoppia** il rapporto diretto tra browser e sito web.

Il client si connette al proxy richiedendo un servizio, e il proxy **valuta cosa fare** con la richiesta: inoltrarla, bloccarla oppure rispondere direttamente con una copia già in memoria.

In pratica, il proxy è la **"macchina ponte"** attraverso cui il client passa prima che la sua richiesta arrivi sulla **WAN**. È un po' come mandare qualcuno a fare la spesa al posto tuo: il negoziante vede lui, non te. 🛒

Fa parte dei [[Device e software di protezione]].

## 🎯 A cosa serve

- **Anonimato** durante la navigazione: il sito vede l'IP del proxy, non quello del client. Un esempio è **Tor**, che in realtà fa passare il traffico attraverso una catena di più nodi, invece che da un singolo proxy.
- **Caching** (*HTTP caching proxy*): memorizza una copia locale degli oggetti web richiesti. Quando qualcun altro li richiede, sono già nella cache del proxy e la risposta è più veloce e leggera per la rete.
- **Barriera di difesa e filtro**: blocca siti e contenuti non consentiti e permette di applicare le **policy aziendali** sulla navigazione (vedi [[SOC - Security Operations Center|audit e compliance]]).

> [!question] Anche la VPN rientra tra i proxy?
> Non esattamente, anche se si somigliano: entrambi fanno sì che il sito di destinazione veda un IP diverso dal tuo.
> - Il **proxy** lavora di solito a **livello applicativo**: gestisce il traffico di una singola applicazione (tipicamente il browser) e **non cifra** necessariamente i dati.
> - La **VPN** lavora a **livello di rete**: crea un **tunnel cifrato** in cui passa *tutto* il traffico del dispositivo.
>
> Il proxy è il fattorino che ritira il pacco al posto tuo, la VPN è il tunnel blindato da cui passa tutta la tua posta. 📦🚇

> [!info] Proxy e firewall: simili ma diversi
> Entrambi filtrano il traffico, ma in modo diverso. Il [[Firewall 🔥🧱|firewall]] controlla i pacchetti che passano (IP, porte, protocolli) e decide se lasciarli passare. Il proxy invece **chiude la connessione del client e ne apre una nuova** verso la destinazione: parla lui al posto del client, quindi può vedere e filtrare le richieste a livello applicativo (URL, tipo di contenuto, ecc.).

%%  Non mettere più al sezione collegamenti, per chè lo fa già obsidian ed è ridondante :)
%%
---

## APPUNTI

