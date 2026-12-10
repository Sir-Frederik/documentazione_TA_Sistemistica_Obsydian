---
tags:
  - incident-response
corso: SOC Analyst Junior
fonte: Udemy
---

## 🚑 Le fasi della risposta agli incidenti

Il corso segue le **4 fasi** di risposta agli incidenti descritte dal **NIST** (vedi [[Piccolo glossario|glossario]]):

1. **Preparazione** (*Preparation*)
2. **Rilevamento e analisi** (*Detection & Analysis*)
3. **Contenimento, eradicazione e recupero** (*Containment, Eradication & Recovery*)
4. **Attività post-incidente** (*Post-Incident Activity*)

![[Pasted image 20261119125346.png]]

Le frecce dello schema dicono già molto: dal contenimento si può **tornare** al rilevamento e all'analisi, e le attività post-incidente **riportano** alla preparazione.

> [!abstract] Aggiornamento 2026: il NIST ha aggiornato la guida
> Il modello a 4 fasi viene dalla **SP 800-61 Rev. 2** del NIST. Ad aprile 2025 il NIST ha pubblicato la **Rev. 3**, che sostituisce la precedente e riorganizza la risposta agli incidenti attorno alle **6 funzioni** del *Cybersecurity Framework 2.0*: **Govern, Identify, Protect** (che coprono la preparazione), **Detect, Respond, Recover** (la gestione vera e propria dell'incidente) e il miglioramento continuo che attraversa tutto.
> Il concetto di fondo non cambia, ma l'incident response viene vista come parte della gestione complessiva del rischio, non come un processo a sé. Il modello a 4 fasi resta comunque molto usato nei SOC e nei corsi, perché è semplice e intuitivo: vale la pena conoscerli entrambi.

### 🔀 Varianti del modello

Le fasi possono essere suddivise in sottofasi o classificate in modo diverso. Alcuni SOC, ad esempio, spezzano la terza fase in più parti, arrivando a **6 fasi** in totale:

![[Pasted image 20261119125913.png]]

1. Preparazione
2. Identificazione
3. Analisi
4. Contenimento
5. Eradicazione e recupero
6. Lezione appresa (*lessons learned*)

È molto simile al modello del **SANS Institute**, l'altro grande riferimento per l'incident response, noto con l'acronimo **PICERL** (*Preparation, Identification, Containment, Eradication, Recovery, Lessons learned*).

### 🔄 Le fasi non sono mai lineari

Le fasi **non sono mai lineari e consequenziali**: dipendono da ciò che emerge durante la gestione dell'incidente. Le scelte fatte vengono rimesse in discussione in **tutte le fasi**, dal rilevamento all'analisi fino alle attività post-incidente, che comprendono anche una **revisione** di ciò che è successo e di ciò che è stato fatto. Da lì si può **tornare alla preparazione** ed eventualmente rimodularla.

Questo è previsto perché il SOC **non è una struttura unica e standard**: è soggetto a grande variabilità, così come lo sono le reti e le infrastrutture che deve proteggere. Più che una catena di montaggio, è un giro dell'oca: a volte si torna indietro di qualche casella, ed è normale. 🎲

## 🛠️ Fase di Preparazione

Comprende tutte le azioni di **progettazione e pianificazione** di un SOC, cioè tutto ciò che serve a creare le migliori condizioni possibili per poter agire quando arriva un incidente. È la fase in cui si affila l'ascia prima di tagliare l'albero. 🪓

Vediamo alcuni esempi.

### 📜 Definizione e stesura delle procedure di incident response

Quando nasce un SOC devono essere redatte delle **procedure di incident response** (spesso chiamate *playbook*), così che ogni membro del SOC sappia come agire in determinati casi: **chi** prende in carico cosa, in **quali tempi**, con **quali modalità** e così via.

### 🗃️ Inventario degli asset (*asset inventory*)

È la **lista degli asset**, cioè di ciò che il SOC deve monitorare: il cosiddetto **perimetro di monitoraggio**. Ogni analista del SOC deve conoscere la rete attraverso l'asset inventory, che può comprendere l'elenco delle macchine, il tipo di sistema operativo, le utenze autorizzate e così via. Più informazioni abbiamo sulle macchine, più il lavoro del SOC può essere accurato.

Ad esempio, un analista deve sapere se una macchina è adibita al **monitoraggio** (come uno scanner di vulnerabilità): in quel caso è autorizzata a generare determinati tipi di traffico che, fuori contesto, potrebbero essere interpretati come malevoli. Senza l'inventario, il SOC rischierebbe di dare la caccia ai propri strumenti. 🙃

### 💼 Impatto sul business degli asset

Il **business impact** indica quanto una macchina è **importante e delicata** per l'azienda, e quindi determina la **gravità dei danni** in caso di incidente. Una macchina di **test**, ad esempio, ha un impatto molto minore rispetto a una macchina di **produzione**.

### 📞 Liste di escalation e contatti di emergenza

È importante stabilire quali sono le **escalation**, sia a livello tecnico sia organizzativo, per l'organizzazione, la gestione e il coordinamento in caso di incidente.

Serve anche un **punto di riferimento in caso di emergenza**: la cosiddetta **crisis room** (o unità di crisi). Si decidono in anticipo i membri della **war room**, che si riunisce in caso di incidenti gravi.

Se il SOC lavora **da remoto per diversi clienti**, è fondamentale sapere, per ognuno, **chi contattare con priorità** per avvisarlo di un attacco in corso.

### 🧾 Gerarchia delle responsabilità (matrice RACI)

La **matrice RACI** definisce la gerarchia delle responsabilità: per ogni attività stabilisce chi deve fare cosa e chi deve essere informato.

> [!info] Cosa significa RACI
> - **R – Responsible**: chi **esegue** materialmente l'attività;
> - **A – Accountable**: chi ne **risponde** e approva il risultato (uno solo per attività);
> - **C – Consulted**: chi viene **consultato** prima di decidere, perché ha competenze utili;
> - **I – Informed**: chi viene **tenuto aggiornato** sull'andamento.
>
> In una crisi, sapere chi decide evita la classica scena in cui tutti aspettano che qualcun altro faccia qualcosa. 🫠

### 📣 Procedure interne di comunicazione

Bisogna stabilire in anticipo **come e quando comunicare internamente** durante un incidente: chi deve essere aggiornato, con quali canali e con quale frequenza. Ad esempio, va tenuto informato il **CISO** (*Chief Information Security Officer*), cioè il responsabile della sicurezza delle informazioni dell'azienda.

## 🔍 Fase di Identificazione e analisi

È conosciuta anche come fase di **rilevamento e allarme**: è il momento in cui ci si accorge di un possibile incidente e se ne fa una prima analisi. Il ruolo principale qui è quello dell'**analista di primo livello** (vedi [[l'Analista SOC#1️⃣ Tier 1 monitoraggio e triage|Tier 1]]).

Comprende:

- il **monitoraggio** di eventi e allarmi;
- la **presa in carico** e il **triage** dell'allarme;
- la **conferma** della tipologia di incidente (o l'individuazione di un falso positivo);
- la **classificazione** di severità e priorità;
- l'**analisi** dell'attacco;
- la **scelta, attivazione e indirizzamento** delle azioni di mitigazione.

Per le ultime voci, quando l'incidente è confermato e serve un'analisi più approfondita, entra in gioco anche il **Tier 2**, a cui il Tier 1 scala l'allarme. È un po' come al pronto soccorso: il triage decide il codice colore, poi arriva lo specialista. 🚑

---

## APPUNTI

