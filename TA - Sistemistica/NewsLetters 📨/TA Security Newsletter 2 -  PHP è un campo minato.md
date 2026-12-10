
**TA Security Newsletter**

Ciao a tutti,
ecco il secondo appuntamento con la newsletter dedicata alla sicurezza informatica.

---

##### Cosa è successo
Dal 21 ottobre è in corso un'ondata di attacchi legata a **PHP2Shell**, il nome dato a due vulnerabilità critiche di PHP, uno dei linguaggi più diffusi per far funzionare i siti web.
Queste falle permettono a un attaccante di prendere il controllo del server che ospita un sito, senza bisogno di credenziali. Da lì può rubare dati, modificare le pagine o usare il sito per diffondere truffe e malware.
Il problema è la diffusione: PHP è usato da circa il *70% dei siti web* nel mondo ed è la base di **WordPress**, la piattaforma più utilizzata per creare siti. Per questo molti siti sono stati messi temporaneamente offline o "in manutenzione", in attesa degli aggiornamenti.
L'aspetto più preoccupante è la velocità: i primi attacchi sono stati osservati già il giorno in cui sono uscite le correzioni. Oggi, anche con l'aiuto dell'intelligenza artificiale, chi attacca riesce a sfruttare una vulnerabilità appena scoperta in poche ore, mentre aggiornare tutti i sistemi richiede inevitabilmente più tempo.

##### Perché ci riguarda
Anche i nostri due siti aziendali, quello ufficiale e quello Learning, sono basati su WordPress. Stiamo monitorando la situazione ogni giorno e ci assicuriamo che PHP sia aggiornato alle versioni corrette.

##### Cosa fare
Non devi installare nulla sul tuo computer: PHP2Shell riguarda i server che ospitano i siti, non i nostri PC. Se però lavori su progetti o server che usano PHP, verifica con noi che siano aggiornati.
Per il resto, basta prestare un po' più di attenzione mentre navighi, anche sui siti che conosci:
- se un sito avvia il download di un file che non hai richiesto, o ti reindirizza su un'altra pagina, chiudi la scheda;
- se un sito ti chiede più volte di inserire le credenziali senza un motivo chiaro, non inserirle;
- se trovi un sito offline o "in manutenzione", non preoccuparti: in questi giorni è normale e non significa che sia stato violato.

Se noti qualcosa di strano sui nostri siti aziendali, o su un sito che hai visitato, segnalacelo subito.

_Fonti:
[Malwarebytes, 21 ottobre 2026](https://www.malwarebytes.com/it/blog/bugs/2026/10/php2shell-why-websites-are-going-offline-for-emergency-security-updates)
[ACN, Agenzia per la Cybersicurezza Nazionale](https://www.acn.gov.it/portale/w/php2shell-aggiornare-immediatamente-i-sistemi-vulnerabili)_

---
##### Attenzione alle false multe via PEC e pagoPA
Il centro che monitora le minacce informatiche per la Pubblica Amministrazione (CERT-AgID), ha segnalato una nuova ondata di email truffa che annunciano una **multa stradale** da pagare tramite **pagoPA**.
La particolarità è che molti di questi messaggi arrivano via **PEC**, da caselle **reali** che i criminali sono riusciti a violare, e per questo sembrano affidabili. Ma una "PEC"  certifica l'invio e la consegna del messaggio, non che chi scrive sia in buona fede. 
Il link porta a una pagina che imita pagoPA e serve a rubare i dati della carta di pagamento.

Per difenderti:
- non pagare mai tramite il link ricevuto: se il messaggio riporta un codice avviso, inseriscilo tu nell'app IO o nel tuo home banking, dove potrai verificare se l'avviso esiste e quale ente lo ha emesso;
- diffida dei messaggi che mettono fretta o minacciano aumenti e sanzioni;
- nel dubbio, contatta direttamente l'ente (per esempio la Polizia Locale) usando i recapiti del suo sito ufficiale, non quelli presenti nel messaggio.

Se ricevi qualcosa di simile sulla PEC aziendale, non aprire link o allegati e segnalacelo.

_Fonti:
[Cybersecurity360, 29 ottobre 2026](https://www.cybersecurity360.it/nuove-minacce/false-multe-via-pec-cert-agid-scopre-il-sistema-dei-truffatori/)
[Geopop](https://www.geopop.it/in-aumento-le-truffe-a-tema-pagopa-e-via-pec-come-difendersi/)_

---

##### La buona pratica: una scansione in più con Malwarebytes
Sui tuoi dispositivi personali puoi affiancare all'antivirus già presente uno strumento gratuito come **Malwarebytes**, disponibile sia per computer sia per smartphone Android.
Come dice il nome, Malwarebytes è un "*antimalware*" e nella versione gratuita non resta sempre attivo a sorvegliare, ma serve a fare una scansione approfondita quando vuoi, per esempio una volta al mese, e convive senza problemi con l’antivirus che hai già (su Windows, Microsoft Defender). Immagina che sia una squadra di sicurezza che ogni tanto mandi a fare la ronda sul tuo PC.

"Perché scaricarlo, se ho un antivirus che mi protegge h24?"
Perché nessun antivirus riconosce il 100% delle minacce e ognuno le cerca in modo diverso: una scansione con uno strumento differente è come chiedere un secondo parere. Malwarebytes, in particolare, è molto efficace contro le minacce che gli antivirus tradizionali tendono a trascurare, come adware e programmi indesiderati.

Puoi scaricarlo dal [sito ufficiale](https://www.malwarebytes.com/it/mwb-download) o, per Android, dal [Google Play Store](https://play.google.com/store/apps/details?id=org.malwarebytes.antimalware&hl=it).

Attenzione però: due antivirus *sempre attivi* sullo stesso PC (per esempio Defender + Avira) si ostacolano a vicenda, rallentano il computer e si fanno lo sgambetto. Malwarebytes gratuito invece entra in azione solo quando avvii tu la scansione, quindi non disturba l'antivirus. In breve: **un solo antivirus attivo** (Defender, Avira, AVG, Avast, Norton ecc.) e **Malwarebytes per i controlli periodici.**
L'app propone spesso la versione a pagamento, ma per una scansione periodica quella gratuita è sufficiente.
Quindi se sullo smartphone o sul PC ti esce un banner che ti propone la versione premium, tu digli che vai di fretta e che non hai spiccioli o che sei in ritardo, e chiudi il banner.

<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border-collapse:collapse;margin:12px 0;">
<tr>
<td bgcolor="#FFF6DB" style="background-color:#FFF6DB;border-left:4px solid #E0A800;padding:5px 16px;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:1.5;color:#1F2933;">
<b style="color:#8A6100;">Curiosità</b><br>
Il malware è un qualsiasi codice o programma creato per danneggiare, sfruttare o compromettere un sistema.<br>
I virus informatici sono un particolare tipo di malware: si legano a un file che, una volta aperto, infetta il PC e si replica, come un vero virus!<br>
</td>
</tr>
</table>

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
