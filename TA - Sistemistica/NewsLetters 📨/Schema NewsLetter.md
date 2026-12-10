# Schema TA Security Newsletter

Schema ricavato dai numeri già inviati (01 - Calendar Phishing, 02 - PHP è un campo minato). Le rubriche facoltative si inseriscono solo se c'è materiale: meglio una newsletter corta che una riempita a forza.

---

## Struttura

**Oggetto e nome file**: `TA Security Newsletter NN - Tema` (numero sempre a due cifre: 01, 02, 03...).

**Intestazione**: **TA Security Newsletter** in grassetto, in cima.

**Apertura**: "Ciao a tutti," e una riga sola, per esempio "ecco il terzo appuntamento con la newsletter dedicata alla sicurezza informatica."

**1. Notizia principale** (sempre presente), divisa in tre titoletti h3:
- **Cosa è successo**: il fatto, con data verificata, spiegato senza gergo.
- **Perché ci riguarda**: il legame concreto con TA (i nostri siti, la PEC aziendale, gli strumenti che usiamo).
- **Cosa fare**: azioni pratiche che ogni collega può fare da solo. Se serve, un elenco puntato breve.
- In fondo, le **Fonti** in corsivo, con nome della testata e data.

**2. Rubriche facoltative** (solo se c'è materiale):
- **Attenzione a...**: una truffa del momento (es. false multe via PEC e pagoPA), con un elenco "Per difenderti:" e l'invito a segnalare.
- **Da aggiornare subito**: solo aggiornamenti che il dipendente può fare da solo (browser, Windows, telefono, app di uso comune). Server e infrastruttura li gestisce il team, non vanno qui.

**3. La buona pratica: {tema}** (sempre presente): un'abitudine o uno strumento da adottare in pochi minuti. Per i software da installare: link solo ai siti o store ufficiali, riferiti ai dispositivi personali; per i PC aziendali si chiede prima al team.

**4. Curiosità** (facoltativa): banner colorato con una spiegazione breve di un concetto (es. cos'è un malware). Il codice è nel modello in fondo.

**5. Saluto**: "Ci vediamo la settimana prossima!"

**6. Chiusura fissa**: titoletto "Hai ricevuto un'email sospetta o hai un dubbio?", i tre indirizzi del team, "Nessuna domanda è troppo banale..." e la firma.

Tra un blocco e l'altro: una linea `---`.

---

## Tono e stile

- Formale ma semplice, tranquillo e rilassato: niente allarmismi, niente toni da emergenza se non serve davvero.
- Battute al minimo: il tono può diventare più leggero gradualmente nei numeri successivi, come concordato con Adriano.
- Si dà del **tu** al lettore; si usa il **noi** per l'azienda e il team.
- Niente gergo tecnico, oppure spiegato in una riga (es. "patch, cioè la correzione").
- Grassetto solo per parole chiave, nomi di menu e combinazioni di tasti.
- Niente emoji decorative nel testo.

---

## Flusso di lavoro

1. Bozza in Obsidian, in questa cartella.
2. Revisione di Genny, approvazione di Adriano.
3. Formattazione finale nell'editor di Aruba Webmail (titoletti, riquadri, link cliccabili).
4. Invio da parte di Natalina dall'indirizzo newsletter@technologyadvising.it.

> {!info} ℹ️ Note pratiche
> - Le immagini incollate in Obsidian (`!{{...}}`) non passano nella mail: vanno inserite a mano nell'editor di Aruba.
> - Per il PDF da Obsidian: disattivare l'opzione che include il nome del file come titolo.

---

## Checklist prima dell'invio

- [ ] Date e numeri verificati sulle fonti
- [ ] Fonti aggiornate per questo numero (non copiate dal precedente) e link funzionanti
- [ ] Link puliti: niente `?utm_source=...` e niente link accorciati
- [ ] Nessun commento `%% %%` di Obsidian rimasto nel testo
- [ ] Refusi, spazi doppi e grassetti rotti controllati
- [ ] Oggetto con numero e tema
- [ ] Immagini inserite a mano nella bozza Aruba

---

## Modello da copiare

```markdown

**TA Security Newsletter**

Ciao a tutti,
ecco il {numero} appuntamento con la newsletter dedicata alla sicurezza informatica.

---

### Cosa è successo
{Il fatto, con data.}

### Perché ci riguarda
{Il legame con TA.}

### Cosa fare
{Azioni pratiche.}

_Fonti:
{Testata, data}(link)_

---

### La buona pratica: {tema}
{Testo.}

<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border-collapse:collapse;margin:12px 0;">
<tr>
<td bgcolor="#FFF6DB" style="background-color:#FFF6DB;border-left:4px solid #E0A800;padding:5px 16px;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:1.5;color:#1F2933;">
<b style="color:#8A6100;">Curiosità</b><br>
{Testo della curiosità.}<br>
</td>
</tr>
</table>

Ci vediamo la settimana prossima!

> "Testo falsa citazione buffa"

cit. _Autore_

---

##### Hai ricevuto un’email sospetta o hai un dubbio?
Non cliccare, non rispondere e scrivi a:
- genny.scognamiglio@technologyadvising.it
- federico.brunetti@technologyadvising.it
- alessandro.crasto@technologyadvising.it

Nessuna domanda è troppo banale: meglio una segnalazione in più che un clic sbagliato.

**Federico Brunetti**
Team Sicurezza (SOC)
```
