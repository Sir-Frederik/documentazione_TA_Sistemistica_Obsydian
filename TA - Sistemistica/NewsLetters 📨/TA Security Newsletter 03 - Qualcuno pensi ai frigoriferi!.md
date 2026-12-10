
**TA Security Newsletter**

Ciao a tutti,
ecco il terzo appuntamento con la newsletter dedicata alla sicurezza informatica.

---

##### Cosa è successo
Da metà ottobre ci sono stati attacchi informatici contro i supermercati di diversi Paesi europei (centinaia solo in Francia!), che hanno portato allo sbrinamento dei loro frigoriferi causando danni per diversi milioni di euro.
Ma come ci sono riusciti? Secondo le prime analisi, sono semplicemente entrati nei pannelli di controllo degli impianti di refrigerazione, che erano raggiungibili da internet e protetti da password deboli o dalle credenziali condivise dei tecnici che li gestiscono da remoto. Nella maggior parte dei casi, inoltre, i loro software erano vecchi e non aggiornati.
Una volta entrati, hanno avviato lo sbrinamento e la temperatura è salita fino a 50 °C (in pratica li hanno "cotti" direttamente nel banco frigo).
Non si sa ancora chi sia stato né perché lo abbia fatto. 
Il 2 novembre ci sono stati attacchi anche in Italia, con alcuni casi in Sicilia, Veneto ed Emilia-Romagna, e considerando che i primi attacchi in Francia sono iniziati l'11 ottobre, direi che non sono stati proprio dei geni della previsione del pericolo...

##### Perché ci riguarda
Gli impianti dei supermercati sono solo un esempio: oggi tantissimi oggetti sono collegati a internet (IoT, Internet of Things), anche in ufficio e a casa. Stampanti, telecamere, smart TV, climatizzatori, router e prese smart hanno spesso gli stessi punti deboli dei frigoriferi colpiti: password di fabbrica mai cambiate, aggiornamenti mai installati, dispositivi vecchi che nessuno controlla più.
Questi attacchi sembrano mirati a creare disagio ai supermercati, quindi difficilmente gli hacker perderebbero tempo ad attaccare il tuo frigorifero o a far impazzire il tuo Roomba®, ma il [rischio](https://www.corriere.it/tecnologia/26_febbraio_23/un-uomo-ha-preso-casualmente-il-controllo-di-7-000-aspirapolvere-robot-776cf430-e22f-4b5e-8c91-542bf230axlk.shtml) che siano violati c'è ed è alto.

##### Cosa fare
- Cambia la password di fabbrica del router e dei dispositivi smart di casa, usando password **diverse** per ciascuno (usa KeePass per salvarle!).
- Tieni aggiornati i dispositivi; se non ricevono più aggiornamenti, forse è il caso di sostituirli.
- Se il tuo router lo permette, collega i dispositivi smart alla rete “ospiti”, separata da quella che usi per lavorare: così, se uno di questi dispositivi venisse violato, sarebbe più difficile raggiungere da lì il computer di lavoro.
- Non collegare dispositivi personali alla rete dell’ufficio senza chiedere prima al team.
- Non condividere le tue credenziali con nessuno, nemmeno con colleghi o fornitori, e non inviarle via email o chat.
- Se in ufficio noti un comportamento strano di stampanti, telecamere o altri apparecchi, segnalacelo.

![[Password_Intime.jpg|505]]

_Fonti:
[Il Post, 12 ottobre 2026](https://ilpost.it/2026/10/12/attacco-informatico-frigoriferi-supermercati-francia)
[Euronews, 2 novembre 2026](https://it.euronews.com/2026/11/02/cyberattacco-ai-supermercati-belgi-frigoriferi-a-70c-cibo-buttato)
[ICT Security Magazine](https://www.ictsecuritymagazine.com/notizie/attacco-hacker-ai-frigoriferi/)_

---

##### La buona pratica: importa le password in KeePass in un colpo solo!
Hai tutte le password salvate su Google e non hai 22 ore a disposizione per trascriverle su KeePass?
No problem, si importano tutte in un colpo solo: basta esportarle da Google in formato *CSV* e importarle su KeePass. Ecco come.

**1.** In Chrome apri *Gestore delle password di Google* → *Impostazioni* → *Esporta password* e clicca **Scarica file**. Windows ti chiederà il PIN per confermare.
![[1_Google_esporta_password.jpg|600]]

**2.** In KeePass, con il database aperto, vai su **File → Importa**.
![[2_KeePass_File_Importa.jpg|600]]

**3.** Scegli il formato **Google Chrome Passwords CSV**, seleziona il file appena scaricato e premi **OK**.
![[3_KeePass_formato_Chrome_CSV.jpg|400]]

**4.** Elimina il file CSV, poi apri il Cestino e scegli **Svuota cestino**: il file contiene tutte le password in chiaro.
![[4_Windows_svuota_cestino.jpg|600]]

**5.** Torna nelle *Impostazioni* del Gestore delle password di Google e clicca **Elimina dati**, per togliere le password da Google.
![[5_Google_elimina_dati.jpg|600]]

Attenzione: l'esportazione include **tutte** le password salvate, sia di lavoro sia personali. Quelle di lavoro **non** devono restare in un password manager online, ma solo in locale su KeePass. Se preferisci tenere su Google quelle personali, invece di usare "Elimina dati" cancella una per una solo le password di lavoro.

Ci vediamo la settimana prossima!

---

##### Hai ricevuto un’email sospetta o hai un dubbio?
Non cliccare, non rispondere e scrivi a:
- genny.scognamiglio@technologyadvising.it
- federico.brunetti@technologyadvising.it
- alessandro.crasto@technologyadvising.it

Nessuna domanda è troppo banale: meglio una segnalazione in più che un clic sbagliato.

A cura di **Federico Brunetti**
Team Sicurezza (SOC)

