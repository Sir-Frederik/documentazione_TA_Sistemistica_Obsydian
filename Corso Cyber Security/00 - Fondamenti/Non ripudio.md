---
tags:
  - fondamenti
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## 🫆 Cos'è il non ripudio

> [!note] Definizione
> Il **non ripudio** (*non-repudiation*) consiste nell'avere una **prova innegabile e verificabile** che una persona o un sistema abbia compiuto un'azione specifica. Chi l'ha compiuta, in seguito, non può negarlo ("ripudiarla").

![[Pasted image 20261203124353.png]]

In pratica funziona come una **raccomandata con ricevuta di ritorno**: il destinatario non può dire "non mi è mai arrivata". 📬

Il non ripudio certifica tre cose:

1. l'**autenticità**: l'azione proviene davvero da quella persona o da quel sistema;
2. l'**[[Integrità|integrità]]**: quello che è stato inviato o firmato non è stato modificato;
3. la **responsabilità** (*accountability*) dell'utente: l'azione gli può essere attribuita con certezza. 🫆

## ✍️ Firma digitale

Oggi lo strumento principale per il non ripudio è la [[Integrità#✍️ Firma digitale|firma digitale]], cioè la versione moderna dell'antico sigillo di ceralacca sulle lettere.

Si crea calcolando l'[[Integrità#🔐Hashing|hash]] del messaggio e cifrando quell'hash con la **chiave privata** del mittente. Essendo privata, è di **proprietà esclusiva** del mittente. Chiunque può decifrare la firma con la **chiave pubblica** corrispondente e confrontare l'hash ottenuto con quello calcolato sul messaggio ricevuto: se coincidono, ha la prova che il messaggio proviene proprio da quell'utente e che è integro.

> [!question] E se la chiave privata venisse rubata?
> Può succedere, ed è proprio il punto debole di tutto il sistema: chi ruba la chiave privata può **firmare al posto del proprietario**. Per questo la chiave privata va protetta con molta cura:
> - di solito è conservata in un dispositivo dedicato da cui **non può essere estratta**, come una **smart card**, un **token USB** o un **HSM** (*Hardware Security Module*). È il caso della firma digitale italiana su smart card o token, o della firma remota protetta da codice OTP;
> - per usarla serve un **PIN** o un secondo fattore di autenticazione.
>
> Se la chiave viene compromessa, il proprietario deve far **revocare** il certificato associato: da quel momento le firme fatte con quella chiave non vengono più considerate valide. È come denunciare il furto del timbro dell'ufficio: quello che viene timbrato dopo la denuncia non conta più. 🚨

## 📜 Traccia di audit sicura

Una **traccia di audit sicura** (*secure audit trail*) è un registro **a prova di manomissione** che annota **chi** ha effettuato un accesso e **cosa** ha fatto, creando così una traccia inconfutabile. Si usa insieme alla [[#✍️ Firma digitale|firma digitale]]: la firma prova *chi* ha firmato, la traccia di audit ricostruisce *tutto quello che è successo* prima e dopo. Per i dettagli su cosa deve contenere e su come si distingue da registro e audit, vedi la [[Contabilità (Accounting)#🧾 Traccia di audit|traccia di audit]] nella nota sulla contabilità.

## 💡 Esempio concreto

I software di firma elettronica, come **Adobe Acrobat Sign** o **DocuSign**, non si limitano a salvare l'immagine della firma fatta a mano: associano la firma a un **hash crittografico** del documento, applicano un **[[SIEM - Security Information and Event Management#🏷️ Campi generali di un evento|timestamp]]** e registrano l'**indirizzo IP** e il **metodo di autenticazione** usato. Alla fine la piattaforma può emettere un **certificato di completamento**, che ha valore legale. ⚖️

> [!tip] Non tutte le firme elettroniche valgono uguale
> In Europa il regolamento **eIDAS** distingue tre livelli: firma elettronica **semplice**, **avanzata** e **qualificata**. Tutte hanno valore legale, ma solo la firma **qualificata** (in Italia la "firma digitale" vera e propria, rilasciata da enti come InfoCert o Aruba) ha automaticamente lo **stesso valore di una firma autografa**. Per le altre, il valore come prova viene valutato caso per caso.

> [!question]- Curiosità: entrare o firmare con SPID e CIE è come una firma digitale?
> In parte sì, ma non sono la stessa cosa.
> **Entrare con SPID o CIE non è firmare.** SPID e CIE sono sistemi di **identità digitale**: servono all'**autenticazione**, cioè a dimostrare *chi sei* quando accedi a un servizio. Il login sul sito dell'INPS apre la porta, ma non firma niente. Il collegamento con il non ripudio però c'è: l'accesso lascia una **traccia di audit** presso il gestore dell'identità, e il chip della CIE funziona proprio come una smart card, con una chiave privata non estraibile protetta da PIN.
> **Con SPID e CIE si può anche firmare**, ma con un valore diverso dalla firma digitale:
> - **Firma con SPID**: prevista dalle linee guida AgID del 2020. Ti autentichi e il gestore SPID appone sul documento un sigillo elettronico qualificato. Ha valore legale verso tutti, ma non tutti i gestori offrono il servizio;
> - **Firma con CIE**: è equiparata a una firma elettronica **avanzata** solo nei rapporti con la **pubblica amministrazione**;
> - **Firma digitale qualificata** (smart card, token o firma remota di InfoCert, Aruba, Namirial...): resta l'unica che vale automaticamente quanto una firma a mano. Spesso, per ottenerla, ci si identifica proprio con SPID o CIE.
>
> In sintesi: SPID e CIE dimostrano **chi sei**, la firma dimostra che **hai approvato quel documento**. 🪪✍️

---

## APPUNTI

