---
data: 2026-11-17
tipo: riunione
titolo: 17-11-2026 Aggiornamento NIS2 con Elios
argomento: Stato di adeguamento NIS2, protezione dei dati, sito web, segnalazioni e 231, continuità operativa
fornitori:
  - Synertech
  - Elios
tags:
  - riunione
  - nis2
  - gdpr
  - dlgs231
  - iso27001
  - continuita-operativa
  - sicurezza
---

Incontro di aggiornamento con [[Elios]] Engineering, consulente *Pasquale Davide*, sullo stato di adeguamento alla ==**[[NIS2]]**== e sugli altri fronti di conformità: protezione dei dati, sito web, segnalazioni e 231, continuità operativa.

> ℹ️ Appunti integrati con le slide dell'incontro (`Slide_IncontroSocieta_TechnologyAdvising_20261105_v24.pdf`). Gli esiti sono ricavati dai **documenti che abbiamo inviato** e da ciò che è **pubblico**: ==se qualcosa esiste e non gli è arrivato, si aggiorna==. Vedi anche [[10-09-2026 GDPR, ISO 27001 e Dlgs 231-2001 con Elios e Synertech]].

**Indice:** [[#🔎 1. Cosa è stato esaminato|1. Cosa è stato esaminato]] · [[#📊 2. Quadro generale|2. Quadro generale]] · [[#🔒 3. Protezione dei dati|3. Protezione dei dati]] · [[#🌐 4. Sito web|4. Sito web]] · [[#📣 5. Segnalazioni e Modello 231|5. Segnalazioni]] · [[#🔄 6. Continuità operativa|6. Continuità operativa]] · [[#🏢 7. Committenti NIS2|7. Committenti NIS2]] · [[#🚨 8. Rilievi urgenti|8. Rilievi urgenti]] · [[#🔗 9. Atti, contratti e catena delle responsabilità|9. Catena delle responsabilità]] · [[#🗺️ 10. Percorso e roadmap|10. Percorso e roadmap]] · [[#📬 11. Cosa ci invieranno|11. Cosa ci invieranno]] · [[#📋 Action item|Action item]]

---

## 🔎 1. Cosa è stato esaminato

- La **checklist compilata** e **55 documenti**: 13 amministrativi e 42 tecnici.
- Il **sito web** `www.technologyadvising.it`: privacy e cookie, dominio e posta, accessibilità, contributi pubblici.
- **Cinque ambiti**: protezione dei dati (GDPR), sito web, segnalazioni (insieme al Modello 231), continuità operativa, requisiti dei committenti NIS2.

### La base da cui partiamo

Secondo Pasquale abbiamo ==una base tecnica vera==:

- **Sistemi certificati**: [[ISO 27001]], ISO 9001, ISO 14001 e UNI/PdR 125 sulla parità di genere.
- **Procedure di sicurezza**: utenti, log, aggiornamenti, backup, ripristino, gestione delle violazioni.
- **Verifiche sul campo**: vulnerability assessment, esercitazione a tavolino e prova di ripristino di ottobre, ben documentate.

Il lavoro da fare è ==portare questa base dove oggi non arriva==: gli **adempimenti normativi** e la **prova** di ciò che si fa.

---

## 📊 2. Quadro generale

| Ambito | Stato | In una frase |
|---|---|---|
| Protezione dei dati | ==da costruire== | mancano 98 documenti su 111, di cui **35 obbligatori** |
| Sito web | da sistemare | privacy e cookie, dominio, accessibilità, contributi pubblici |
| Segnalazioni e 231 | con il Modello 231 | seguono il Modello 231; il canale per la parità di genere è già attivo, ma senza informativa |
| Continuità operativa | parziale | piani ed esercizi ci sono, manca l'**analisi d'impatto** |
| Committenti NIS2 | misure presenti, ==prove da costruire== | le misure ISO 27001 ci sono, ma nessuno dei **95 requisiti** è dimostrato per intero |

---

## 🔒 3. Protezione dei dati

TA ha ==**due ruoli** e quindi **due serie di obblighi**==:

- **Titolare del trattamento**, per i dati propri (personale, candidati, clienti, sito). Servono: **registro art. 30.1**, **informative**, **autorizzazioni art. 29**, regole di **conservazione dei dati**.
- **Responsabile e sub-responsabile**, per i committenti ([[Protezione Civile]], ASL, IRCCS Pascale, Università). Servono: **registro art. 30.2**, **atti art. 28 firmati**, **controllo dei propri fornitori**.

Mancano ==**98 documenti su 111**== del kit: **35 obbligatori**, 45 raccomandati e 18 volontari. La nostra stessa checklist lo dice già: «Non abbiamo ancora il GDPR».

> ℹ️ È il kit standard della loro piattaforma per il tipo di attività; ogni tipo di documento conta una volta. Con il **Modello 231** i documenti attesi salgono a **124**.

---

## 🌐 4. Sito web

Interventi **circoscritti** ma ==visibili a tutti==:

- **Privacy e cookie**: i cookie sono in regola (96%) dopo la **rimozione del video YouTube**, ma il link alla **Privacy Policy** ==porta a una pagina inesistente==.
- **Dominio e posta**: il dominio ==**scade il 15 gennaio 2027**== ed è **intestato a una S.a.s.**; il **DNSSEC è assente** e le **protezioni della posta** sono da rafforzare.
- **Accessibilità**: ==insufficiente==, punteggio tecnico **65/100**. La **L. 4/2004** vale anche per gli appaltatori di servizi informatici e per chi riceve contributi per servizi online: ==manca la Dichiarazione di accessibilità==.
- **Contributi pubblici**: gli importi concessi sono nelle pagine dei progetti, ma non nella forma richiesta dalla norma: ==manca il **prospetto annuale delle somme incassate**==. *Marco Giorgino* dice che abbiamo già la **lista dei progetti e dei contributi**; *Pasquale* se lo segna e **andrà a verificare**.

---

## 📣 5. Segnalazioni e Modello 231

**Oggi** non siamo obbligati: abbiamo **43 dipendenti** e il **Modello 231 non è ancora adottato**. Sul sito c'è già il **canale per la parità di genere** (UNI/PdR 125).

**Con la delibera del Modello 231** diventiamo ==obbligati== per i reati 231 e le violazioni del Modello, con **solo canale interno** (niente canale ANAC).

Gli interventi da fare insieme:

- **Modello 231**: procedura, gestore e sostituto, canale scritto e orale, comunicazione ai sindacati, formazione.
- **Ricadute privacy**: valutazione d'impatto, informative, misure di sicurezza, contratto con il fornitore del canale.

> ℹ️ Ogni scelta sul canale ha effetti sulla protezione dei dati: per questo le ricadute privacy vanno previste ==insieme== agli interventi 231. Riferimenti: D.Lgs. 24/2023 artt. 2, 3 e 13; D.Lgs. 231/2001 art. 6, c. 2-bis.

---

## 🔄 6. Continuità operativa

La catena ==si interrompe all'inizio==:

| Anello | Stato | Dettaglio |
|---|---|---|
| Analisi d'impatto | ==manca== | da fare con i committenti |
| Obiettivi di ripristino | da rivedere | ricavati dai sistemi, non dagli impatti |
| Piani | da approvare | ci sono, ma senza l'approvazione del vertice |
| Copie | ==incoerenti== | RPO di 24 ore, ma copia solo due volte a settimana |
| Prova | da ripetere | il ripristino di ottobre ==non è stato superato== |

Cosa **funziona già**: struttura decisionale, soglie di attivazione, esercitazione a tavolino di ottobre.

La continuità ==vale due volte==: la chiedono i **committenti NIS2** e l'**art. 32 del GDPR**, quindi si affronta una volta sola.

> ℹ️ Requisiti esaminati: **64** (ISO 22301, fornitore NIS2, GDPR, DPA EY). Esito: 5 con condizioni, 41 parziali, 8 non previsti, 4 assenti o contrari, 6 da documentare.

---

## 🏢 7. Committenti NIS2

I **committenti** sono soggetti NIS2 e devono controllare la propria **catena di fornitura**, quindi ==chiedono le misure a noi==. TA **non è soggetto diretto**, ma è **fornitore rilevante NIS** dei committenti.

Le misure [[ISO 27001]] ci sono, ma ==nessuno dei 95 requisiti è ancora dimostrato per intero==: così come sono, non soddisfano i requisiti NIS2. Esito sui **95 requisiti** (misure di base ACN e clausole dei contratti di trattamento): **43 parziali**, **43 non soddisfatti**, 7 non verificabili, 2 non applicabili.

Tre lacune specifiche:

- **Incidenti**: ==nessuna procedura per avvisare il committente in tempo per le sue 24 ore==.
- **Ripristino**: impegni concordati ==solo con [[Protezione Civile]] e ASL Napoli 3==.
- **Accessi**: **MFA non documentata**, utenze **non riesaminate**, **amministratori di sistema non designati**.

### Gli altri temi come fornitori

| Area | Esiti | Cosa serve per dimostrarlo |
|---|---|---|
| Governo e rischio | 30: 14 parziali, 12 non soddisfatti | ruoli di sicurezza istituiti dal vertice, piano dei rischi approvato, riesame periodico |
| Catena di fornitura | 7: 3 parziali, 2 non soddisfatti | personale con accessi per committente; elenco dei nostri fornitori con requisiti e contratti |
| Accessi, reti e dati | 34: 19 parziali, 14 non soddisfatti | MFA, utenze privilegiate separate, sistemi aggiornati, copie fuori linea |
| Incidenti e continuità | 21: 7 parziali, 12 non soddisfatti | avviso al committente entro le sue 24 ore; tempi di ripristino garantiti e provati |
| Formazione | 3: 3 non soddisfatti | piano e registro della formazione, compreso il vertice |

Si parte da protezione dei dati, sito e segnalazioni; la continuità operativa va già in questa direzione. Gli altri temi si affrontano dopo, fino ad arrivare a un ==**dossier del fornitore per ogni committente**==.

---

## 🚨 8. Rilievi urgenti

Da affrontare ==senza aspettare la relazione==:

- **DPO**: è indicato nei documenti, ma servono **designazione**, **comunicazione al Garante** e **valutazione del conflitto di interesse**.
- **Credenziali**: ==in chiaro in **3 documenti tecnici**==, da **cambiare** e **togliere**.
- **[[Protezione Civile]]**: per le **vulnerabilità critiche di settembre** ==manca la verifica dopo le correzioni==.
- **Database e cifratura**: ==**database raggiungibili da Internet**==; **dati sanitari** con **cifratura da aggiornare**.
- **Copie e ripristino**: ==nessuna **copia fuori linea**==; **prova di ripristino** da **ripetere**.

> ⚠️ Il punto sui database esposti è coerente con quanto emerso nel [[Resoconto sicurezza cluster TA_K8S_Svil]] (12 endpoint raggiungibili da Internet senza restrizioni IP).

---

## 🔗 9. Atti, contratti e catena delle responsabilità

Si parte da ==due fili, con un unico risultato==:

- **Atti di designazione a responsabile**: per ogni committente, chi è il titolare, chi ci designa (direttamente o tramite l'appaltatore), atto firmato e completo, sub-responsabili autorizzati.
- **Contratti e capitolati in ottica NIS2**: cosa chiede ogni committente su misure di sicurezza, avviso degli incidenti, tempi di ripristino, audit, personale e subfornitori.

Il risultato è ==**una scheda per committente**==, che alimenta il **registro art. 30.2** e diventa il **dossier del fornitore**.

La catena delle responsabilità:

1. **Committente**: titolare del trattamento e soggetto NIS2.
2. **Appaltatore**, se c'è: responsabile (per il Pascale è **EY Advisory**).
3. **Technology Advising**: responsabile o sub-responsabile, fornitore rilevante NIS.
4. **Nostri fornitori** (cloud, database, sviluppo esterno): sub-responsabili, ==oggi senza atti né requisiti==.

> ⚠️ Gli obblighi **scendono lungo la catena**: ciò che il committente chiede a noi va chiesto, per contratto, ai nostri fornitori (art. 28.4 GDPR). ==Oggi l'unico atto ricevuto è quello con EY per il Pascale.==

---

## 🗺️ 10. Percorso e roadmap

### Il percorso proposto

**Breve termine:** rilievi urgenti; ==decisione sul DPO== con valutazione del conflitto di interesse; **designazione degli amministratori di sistema**; **registri art. 30.1 e 30.2**; sito (privacy e cookie, dominio, riepilogo dei contributi).

**Medio termine:** documenti GDPR completi; segnalazioni con il Modello 231; analisi d'impatto e obiettivi di ripristino; avviso incidenti, accessi, MFA, utenze privilegiate.

**Lungo termine:** dossier del fornitore per committente; prove di ripristino superate; audit interni e riesame della direzione.

L'ordine è quello dell'incontro: prima protezione dei dati, sito e segnalazioni, poi continuità e requisiti dei committenti.

### La roadmap delle competenze

| Lato società                | Breve termine                                                                                                       | Medio termine                                                       | Lungo termine                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------- |
| Direzione                   | decisione sul DPO; un responsabile per ogni rilievo urgente                                                         | approvazione di piani e policy; delibera del Modello 231            | riesame della direzione                 |
| Sistemi e sicurezza         | designazione amministratori di sistema; credenziali, database esposti, copie fuori linea, verifica delle correzioni | accessi e MFA, utenze privilegiate separate, avviso degli incidenti | prove di ripristino superate            |
| Sviluppo                    | cifratura dei dati sanitari                                                                                         | accessibilità e protezione dei dati nei prodotti                    | evidenze per il dossier del fornitore   |
| Privacy e contratti         | registri art. 30.1 e 30.2                                                                                           | informative, atti art. 28, valutazioni d'impatto, segnalazioni      | audit interni e dossier per committente |
| Personale e amministrazione | elenco dei finanziamenti pubblici                                                                                   | autorizzazioni art. 29, sindacati, formazione                       | formazione periodica                    |
| Sito e comunicazione        | privacy e cookie, dominio, riepilogo annuale dei contributi                                                         | dichiarazione di accessibilità e correzioni del sito                | verifica annuale                        |

> ℹ️ ==Da decidere insieme==: per ogni riga, **chi se ne occupa** e se la competenza è **interna** o va **cercata fuori**.

---

## 📬 11. Cosa ci invieranno

**Subito:**

1. le **relazioni sul sito**: privacy e cookie, dominio e posta, contributi pubblici;
2. la **relazione sull'accessibilità**, in PDF accessibile verificato;
3. la **scheda su atti e contratti dei committenti** e l'**elenco delle domande e dei documenti**.

**Dopo le nostre risposte**, entro il termine concordato:

4. la **relazione dell'audit iniziale**, basata sulle risposte all'elenco delle domande;
5. la **relazione sulla continuità operativa** (ciò che non esiste viene registrato come da costruire);
6. **una scheda per committente**, appena arrivano atti di designazione e contratti.

---

## 📋 Action item

**Subito**

- [ ] Inviare **tutto ciò che abbiamo per il modello 231**
- [x] Decidere **chi se ne occupa** per ogni riga della roadmap (interno o esterno)
- [ ] Nominare **un responsabile per ogni rilievo urgente**
- [ ] Cambiare e togliere le **3 credenziali in chiaro** dai documenti tecnici
- [ ] DPO: **designazione**, **comunicazione al Garante**, **valutazione del conflitto di interesse**
- [ ] Limitare l'accesso da Internet ai **database**
- [ ] Verificare le **correzioni** delle vulnerabilità critiche di settembre (Protezione Civile)
- [ ] Aggiornare la **cifratura dei dati sanitari**
- [ ] Predisporre **copie fuori linea** e **ripetere la prova di ripristino**
- [ ] Designare gli **amministratori di sistema**

**Al ricevimento del materiale di Elios**

- [ ] Rispondere all'**elenco delle domande e dei documenti**
- [ ] Raccogliere **atti di designazione** e **contratti** di ogni committente
- [ ] *Pasquale*: verificare la **lista progetti e contributi pubblici** indicata da *Marco Giorgino*

**Breve e medio termine**

- [ ] Registri **art. 30.1** e **art. 30.2**
- [ ] Sito: **link Privacy Policy**, **rinnovo e intestazione del dominio** (scade il 15/01/2027), **DNSSEC** e protezioni della posta, **Dichiarazione di accessibilità**, **prospetto annuale dei contributi**
- [ ] Documenti GDPR mancanti, partendo dai **35 obbligatori**
- [ ] Informativa per il **canale di segnalazione** della parità di genere
- [ ] Continuità operativa: **analisi d'impatto** con i committenti, revisione degli **obiettivi di ripristino**, **approvazione dei piani**, allineare **frequenza delle copie e RPO**
- [ ] **Procedura di avviso incidenti** ai committenti, compatibile con le loro **24 ore**
- [ ] **MFA** documentata, **riesame delle utenze**, **utenze privilegiate separate**
- [ ] **Piano e registro della formazione**, compreso il vertice
- [ ] Atti e requisiti per i **nostri fornitori** (cloud, database, sviluppo esterno)

---



