
**TA Security Newsletter** - Che PEC-cato

Ciao a tutti,
ecco il settimo appuntamento con la newsletter dedicata alla sicurezza informatica.

---

### Cosa è successo
Il *3 dicembre* il **CERT-AGID** e la **Polizia Postale** hanno lanciato l'allarme su una campagna di PEC false a nome della **Procura della Repubblica di Roma** e della sua Sezione di Polizia Giudiziaria.

I messaggi arrivano da caselle PEC aperte apposta per la truffa, con nomi che iniziano per "polizia" o "poliziapostale", e hanno allegati che sembrano atti ufficiali: intestazioni, stemmi, timbri e firme.

La richiesta cambia a seconda di chi la riceve:
- agli **alberghi** chiedono i documenti d'identità degli ospiti delle ultime 72 ore, le camere occupate e come hanno pagato;
- alle **agenzie immobiliari** chiedono i contratti di affitto e di vendita, con documenti, importi e dati fiscali dei clienti, tutto in un unico file ZIP.

E per non lasciarti il tempo di pensare: scadenza di **12 ore**, minacce di conseguenze legali e l'ordine di non dirlo a nessuno, "per segreto investigativo".
Insomma, un atmosfera molto Noir 🕵️‍♂️.


#### Cosa fare
- Una richiesta di documenti riservati con scadenza di poche ore e l'invito a non dirlo a nessuno è un campanello d'allarme, anche se arriva via PEC e sembra firmata da un'autorità.
- Non rispondere e non inviare nulla.
- Non tenerla per te, anche se il messaggio te lo chiede: avvisa il tuo responsabile e scrivici.
- Se vuoi verificare, cerca tu i recapiti sul sito ufficiale dell'ufficio giudiziario, mai quelli scritti nel messaggio.

_Fonti:
[CERT-AGID, 3 dicembre 2026](https://cert-agid.gov.it/news/false-richieste-di-documenti-riservati-via-pec-a-nome-della-procura-di-roma/)
[Pasquale Pillitteri, 4 dicembre 2026](https://pasqualepillitteri.it/news/38991/falsa-pec-procura-roma-hotel)_

---

##### Attenzione a... le false scadenze
Nella settimana dal 28 novembre al 4 dicembre il trucco più usato dai truffatori in Italia è stato il **rinnovo**: email che avvisano che un dominio, una casella o un abbonamento stanno per scadere. Il CERT-AGID ne ha contate 24 campagne, e il marchio più imitato è **Aruba**, che è anche il fornitore della nostra posta e del nostro sito.

Per difenderti:
- se ti arriva un avviso di scadenza di un servizio aziendale, non pagare e non cliccare: giralo a noi e lo verifichiamo;
- per i tuoi servizi personali, controlla la scadenza entrando tu nel sito o nell'app del fornitore, non dal link nell'email.

_Fonte: [CERT-AGID, sintesi della settimana 28 novembre - 4 dicembre](https://cert-agid.gov.it/news/sintesi-riepilogativa-delle-campagne-malevole-nella-settimana-del-28-novembre-4-dicembre/)_

---

##### La buona pratica: fai pulizia nelle estensioni del browser

![[images (1).jpg|139]]

Le estensioni sono i piccoli programmi che si aggiungono al browser: il traduttore, il blocco della pubblicità, il cercatore di coupon. Molte sono utili, ma alcune possono leggere tutto quello che vedi nelle pagine web.

Un esempio di questi giorni: **Remus**, un malware studiato dai ricercatori di Gen Digital, installa in Chrome una finta estensione chiamata **"Google Sheets"** che legge le email di Gmail e le manda ai criminali. Chiudere il browser o cambiare la password non basta, perché l'estensione si riattiva al login successivo.

Bastano due minuti:
1. Apri **chrome://extensions** in Chrome oppure **edge://extensions** in Edge (in Firefox: **about:addons**).
2. Scorri l'elenco e, per ogni estensione, chiediti: l'ho installata io? La uso ancora?
3. Quelle che non usi più: **Rimuovi**.
4. Se sul PC di lavoro trovi un'estensione che non riconosci, o vedi attiva la **Modalità sviluppatore** senza sapere perché, non limitarti a toglierla: scrivici, potrebbe essere arrivata insieme a qualcos'altro.

_Fonte: [Punto Informatico, 30 novembre 2026](https://www.punto-informatico.it/remus-ruba-email-gmail-estensione-chrome/)_

<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border-collapse:collapse;margin:12px 0;">
<tr>
<td bgcolor="#FFF6DB" style="background-color:#FFF6DB;border-left:4px solid #E0A800;padding:5px 16px;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:1.5;color:#1F2933;">
<b style="color:#8A6100;">Curiosità</b><br>
La <b>PEC</b> (Posta Elettronica Certificata) ha lo stesso valore legale di una raccomandata con ricevuta di ritorno: per ogni messaggio il gestore rilascia una <i>ricevuta di accettazione</i> quando lo spedisci e una <i>ricevuta di avvenuta consegna</i> quando arriva nella casella del destinatario. Proprio come la raccomandata, però, certifica il viaggio e non il contenuto: il postino ti garantisce che la lettera è arrivata, non che chi l'ha scritta dica la verità.<br>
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
