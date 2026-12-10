
**TA Security Newsletter** - Tu, robot

Ciao a tutti,
ecco il sesto appuntamento con la newsletter dedicata alla sicurezza informatica.

---

### Cosa è successo
Il *27 novembre* il **CERT-AGID**, la struttura dell'*Agenzia per l'Italia Digitale* che tiene d'occhio le campagne malevole in Italia, ha scoperto una pagina trappola ospitata su un indirizzo collegato al sito di una scuola italiana.

La pagina imitava il classico controllo "Non sono un robot" che vediamo ogni giorno su tanti siti. 
Solo che, invece di chiederti di spuntare una casella, ti dava delle "istruzioni per la verifica":
1. premi **Windows + X**;
2. premi **I** per aprire il Terminale;
3. incolla con **Ctrl + V**;
4. premi **Invio**.

Il trucco è tutto qui: la pagina aveva già copiato di nascosto un comando negli appunti. Seguendo le istruzioni, sei tu a installare sul PC un malware chiamato **Olympic**, che permette ai criminali di vedere il tuo schermo, usare mouse e tastiera, registrare quello che digiti e prendere i tuoi file.

Ironia della sorte: un robot non ci sarebbe mai cascato 🤖

La tecnica si chiama **ClickFix** e non è nuova: da mesi compare in campagne in tutto il mondo, perché non sfrutta un difetto del computer ma la nostra fiducia.

#### Perché ci riguarda
Usiamo tutti un PC Windows, e il Terminale si apre con due tasti, senza bisogno di permessi da amministratore. Antivirus e aggiornamenti qui possono non bastare: il comando lo lanci tu, quindi per il computer è un'operazione voluta.
E stavolta controllare l'indirizzo, come abbiamo visto nella scorsa newsletter, non sarebbe servito: il sito era vero, solo che qualcuno ci aveva nascosto dentro la trappola.

#### Cosa fare
- Un vero controllo "Non sono un robot" ti chiede al massimo di spuntare una casella o di scegliere delle immagini. **Non ti chiederà mai** di premere combinazioni di tasti, aprire finestre o incollare qualcosa.
- Se una pagina ti dà istruzioni del genere, chiudila e basta.
- Non incollare mai in **Esegui**, nel **Terminale** o in **PowerShell** comandi presi da una pagina web, da un'email o da una chat, anche se sembrano innocui.
- Se hai già seguito le istruzioni, leggi **la buona pratica** qui sotto e scrivici subito.
-
![[Pasted image 20261130151405.png|157]]
  
  
  

_Fonti:
[CERT-AGID, 27 novembre 2026](https://cert-agid.gov.it/news/clickfix-falsa-verifica-cloudflare-su-un-portale-scolastico-diffonde-nuovo-rat-olympic-0-1-0/)
[Pasquale Pillitteri, 28 novembre 2026](https://pasqualepillitteri.it/news/37392/clickfix-cloudflare-rat-olympic-sito-scolastico)_

---

##### La buona pratica: hai cliccato? Ecco cosa fare
Capita a tutti, anche a chi la sicurezza la fa di mestiere. Quello che conta è come reagisci nei primi minuti:
1. **Scollega il PC dalla rete**: togli il cavo o spegni il Wi-Fi. Così il malware non può più comunicare con chi lo controlla.
2. **Avvisa subito il team**, anche dal telefono.
3. **Non provare a sistemare da solo** e non cancellare nulla: le tracce ci servono per capire cosa è successo.
4. **Annota** cosa hai fatto e quando: quale pagina, quale email, cosa hai cliccato o incollato.
5. Dopo averci avvisato, **cambia le password** che usavi su quel computer, partendo da email e banca, usando un altro dispositivo.

Non c'è niente di cui vergognarsi: una segnalazione arrivata subito vale molto più di un errore tenuto nascosto.

[approfondimento](https://www.geopop.it/la-truffa-del-falso-captcha-come-capire-se-la-verifica-non-sono-un-robot-nasconde-un-malware/)

<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border-collapse:collapse;margin:12px 0;">
<tr>
<td bgcolor="#FFF6DB" style="background-color:#FFF6DB;border-left:4px solid #E0A800;padding:5px 16px;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:1.5;color:#1F2933;">
<b style="color:#8A6100;">Curiosità</b><br>
<b>RAT</b> sta per <i>Remote Access Trojan</i>, cioè "trojan ad accesso remoto": un programma che si nasconde nel computer e permette a qualcun altro di comandarlo a distanza, come se fosse seduto davanti al tuo schermo. Olympic, il malware di questa settimana, è proprio un RAT. E in inglese <i>rat</i> vuol dire "ratto": in effetti si infila dove non dovrebbe e lavora quando non lo vedi.<br>
</td>
</tr>
</table>
---
##### Da aggiornare

- **Google Chrome**: il 23 novembre Google ha corretto una falla critica. Aggiorna alla versione **158.0.8127.88** o successiva (su Android 158.0.8127.92). Vai qui: chrome://settings/help
- Già che ci sei, apri edge://settings/help e controlla che anche **Edge** sia aggiornato.


Ci vediamo la settimana prossima!

---

##### Hai ricevuto un’email sospetta o hai un dubbio?
Non cliccare, non rispondere e scrivi a:
- genny.scognamiglio@technologyadvising.it
- federico.brunetti@technologyadvising.it
- alessandro.crasto@technologyadvising.it

Nessuna domanda è troppo banale: meglio una segnalazione in più che un clic sbagliato.

**Federico Brunetti**
Team Sicurezza (SOC)
