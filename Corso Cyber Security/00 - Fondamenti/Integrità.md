---
tags:
  - fondamenti
  - cia
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## ✅ Cos'è l'integrità

> [!note] Definizione
> L'**integrità** (*Integrity*) garantisce che i dati restino **corretti, completi e affidabili**, e che non vengano **modificati** senza autorizzazione, né per errore né in modo malevolo.

È il secondo pilastro della [[Triade CIA]].

## ❓ Perché è importante

L'integrità serve a:

1. garantire l'**accuratezza** dei dati;
2. mantenere la **fiducia**;
3. assicurare il **corretto funzionamento** dei sistemi.

### 🎯 Accuratezza dei dati

L'integrità **non** riguarda il fatto che un dato sia vero o falso, ma il fatto che sia **rimasto invariato** rispetto alla sua forma originale. Un dato modificato senza autorizzazione diventa **corrotto**, e le decisioni prese sulla base di un dato corrotto portano inevitabilmente a esiti negativi.

> [!important] Ricorda
> Mantenere i dati **inalterati** è di importanza ** fondamentale**.

### 🧐 Fiducia

Se gli utenti non possono fidarsi dei dati che vedono sullo schermo, finiscono per non fidarsi più del sistema nel suo complesso. Immagina se il tuo conto in banca mostrasse una cifra diversa da quella che hai davvero: cambieresti banca in men che non si dica. È proprio l'integrità a rendere credibile un sistema digitale.

### ⚙️ Operatività dei sistemi

Oggi moltissimi sistemi prendono decisioni **in automatico** in base ai dati che possiedono. Se qualcuno manomettesse quei dati, il sistema prenderebbe decisioni... catastrofiche. 💥

## 🛠️ Cinque metodi per mantenere l'integrità

### 🔐Hashing

Un **hash** è un valore di **lunghezza fissa** calcolato con una funzione matematica **unidirezionale**: dal dato si ottiene l'hash, ma dall'hash non si può risalire al dato. Basta cambiare **un solo bit** del dato per ottenere un hash completamente diverso.

Se si calcola l'hash di un file (ad esempio con **SHA-256**) prima dell'invio e dopo l'arrivo, i due valori devono coincidere. Se non coincidono, si ha la certezza che il file è stato **modificato** lungo il percorso.

![[Pasted image 20261201111019.png|476]]

> [!important] Ricorda
> L'hashing è il **pilastro** del processo di verifica dell'integrità.

> [!info] Cos'è lo SHA
> **SHA** sta per *Secure Hash Algorithm*: è una famiglia di funzioni di hash standardizzate. **SHA-256** produce sempre un hash di 256 bit (64 caratteri esadecimali), che si tratti di una parola o di un file da 10 GB. Algoritmi più vecchi come **MD5** e **SHA-1** oggi sono considerati **insicuri**, perché si è riusciti a creare file diversi con lo stesso hash (le cosiddette *collisioni*).
> Spesso, quando scarichi un programma, il sito indica il suo hash SHA-256 proprio per permetterti di verificare che il file non sia stato alterato.

### ✍️ Firma digitale

La **firma digitale** combina l'hash con la **crittografia asimmetrica**:

1. il mittente calcola l'hash del messaggio e lo **cifra con la propria chiave privata**: questa è la ==firma==;
2. invia il messaggio insieme alla firma;
3. il destinatario **decifra la firma con la chiave pubblica** del mittente, ottenendo l'hash originale;
4. il destinatario calcola a sua volta l'hash del messaggio ricevuto e lo **confronta** con quello decifrato.

Se i due valori coincidono, il destinatario ha la conferma di due cose:

- **integrità**: il messaggio è arrivato senza modifiche;
- **autenticità**: il messaggio proviene davvero dal possessore di quella chiave privata.

Da queste due conferme deriva il [[Non ripudio|non ripudio]] (*non-repudiation*): il mittente non può negare di aver inviato il messaggio, perché solo lui possiede la chiave privata con cui è stato firmato. Il non ripudio quindi è una **conseguenza** di integrità e autenticità.

> [!question] Chiave privata e chiave pubblica: non sono la stessa chiave?
> No, sono **due chiavi diverse** ma **legate matematicamente** tra loro: formano una **coppia**. Quello che viene cifrato con una si può decifrare **solo** con l'altra.
> - La **chiave privata** resta **sempre e solo** al mittente e non viene mai inviata a nessuno.
> - La **chiave pubblica** invece può essere data a **chiunque**: di solito viene distribuita tramite un **certificato digitale**, che garantisce che appartenga davvero a quella persona.
>
> Il trucco sta proprio qui: **tutti** possono verificare la firma (perché la chiave pubblica ce l'hanno tutti), ma **solo il proprietario** può crearla (perché la chiave privata ce l'ha solo lui). È come un timbro unico in ceralacca: chiunque può riconoscerlo e controllare che sia intatto, ma solo chi possiede il sigillo può apporlo. 🔏
> Nella crittografia "classica" per la **riservatezza** il meccanismo si inverte: si cifra con la chiave **pubblica** del destinatario, e solo lui potrà decifrare con la sua chiave **privata**.

### 🧮 Checksum

È **simile a un hash**, ma usa un algoritmo molto più semplice e produce un valore più piccolo. È ottimo per individuare una **corruzione accidentale** (un po' come la bustarella arrivata al politico "per errore" 😏), ad esempio un bit invertito o un errore in un pacchetto di rete.

Non è però abbastanza robusto contro un **attaccante determinato**, che potrebbe modificare il dato e ricalcolare il checksum senza difficoltà. Va bene quindi solo per un **semplice controllo** di integrità.

### 🚪 Controllo degli accessi

Non puoi corrompere **** i dati se non puoi accedervi.

![[Pasted image 20261201121708.png|186]]

Per garantire che solo gli utenti autorizzati possano accedere ai dati (e modificarli) si usano:

- **autorizzazioni**: i permessi assegnati su file, cartelle e sistemi (lettura, scrittura, modifica);
- **accesso basato sui ruoli** (*RBAC*, *Role-Based Access Control*): i permessi non si danno alla singola persona, ma al **ruolo** che ricopre (es. "contabilità", "sviluppatori"), e chi entra in quel ruolo li eredita;
- **principio del minimo privilegio**.

> [!info] Il principio del minimo privilegio
> Il **principio del minimo privilegio** (*principle of least privilege*) stabilisce che ogni utente, programma o sistema deve avere **solo i permessi strettamente necessari** per svolgere il proprio lavoro, e **solo per il tempo necessario**. Niente di più.
> In questo modo, se un account viene compromesso, i danni restano limitati a quello che quell'account poteva fare. Ad esempio, chi deve solo leggere un report non ha bisogno dei permessi di modifica, e un utente normale non lavora tutti i giorni come amministratore.
> In pratica: dai a ognuno le chiavi solo delle stanze in cui deve entrare, non il passe-partout dell'intero palazzo. 🗝️

### 🔍 Audit

Consiste nell'effettuare **verifiche periodiche**. Gli audit esaminano i registri di sistema (log), le modifiche alla configurazione e i registri di accesso, per individuare **a posteriori** eventuali modifiche non autorizzate. Sono quindi un **controllo di sicurezza** che scopre i problemi dopo che sono avvenuti.

Per questo vanno fatti a **cadenza regolare**, prima che eventuali problemi si diffondano a macchia d'olio.

---

## APPUNTI

