**SonarQube** è uno strumento che ==legge il codice sorgente e ne giudica qualità e sicurezza **senza eseguirlo**==. È il nostro strumento di **SAST** (vedi [[Tipi di analisi di sicurezza]]) e gira come tappa della pipeline su [[🫖Jenkins]]. 🔍

---

## 🤯 Il problema che risolve

In un progetto vero il codice cresce ogni giorno e lo scrivono persone diverse. La revisione "a occhio" di un collega è preziosa, ma è lenta, stancante e incostante: il lunedì mattina si nota tutto, il venerdì pomeriggio molto meno. Così, piano piano, si accumulano **bug**, **falle di sicurezza**, **codice duplicato** e funzioni illeggibili che nessuno ha più il coraggio di toccare.

SonarQube fa una ==revisione automatica a ogni modifica==, sempre con le stesse regole e senza stancarsi mai. E soprattutto può **fermare** il codice che non rispetta la soglia minima prima che arrivi in produzione.

---

## 📚 L'analogia del correttore di bozze

Immagina una casa editrice. Prima che un libro vada in stampa, un **correttore di bozze** legge ogni pagina e segna con la penna rossa:

- gli **errori di grammatica**, che rendono la frase sbagliata (i **bug**);
- le **frasi che potrebbero causare guai legali** (le **vulnerabilità**);
- i **periodi contorti**, corretti ma faticosi da leggere (il codice poco **manutenibile**);
- le **pagine copiate e incollate** due volte (le **duplicazioni**).

L'editore poi ha una regola fissa: ==se ci sono errori gravi, il libro non va in stampa==. Quella regola è il **Quality Gate**. 🚦

---

## 🧱 I concetti chiave

### 📏 Regole e Quality Profile
Una **regola** è un singolo controllo, ad esempio *"non concatenare input dell'utente dentro una query SQL"*. Ce ne sono migliaia, divise per linguaggio (Java, JavaScript, Python, PHP...).
Un **Quality Profile** è l'**insieme di regole** attive per un linguaggio. Quello predefinito si chiama **Sonar way**.

### 🐞 Issue
Ogni volta che il codice viola una regola, SonarQube crea una **issue**, cioè una segnalazione con file, riga, gravità e spiegazione di come correggerla.
Nelle versioni recenti (dalla 10.x) le issue sono raggruppate per ==qualità del software==: **Security**, **Reliability** (affidabilità) e **Maintainability** (manutenibilità). In molti tutorial trovi ancora la vecchia classificazione **Vulnerability**, **Bug** e **Code Smell**: il concetto è lo stesso, cambiano i nomi.

### 🔥 Security Hotspot
Non tutto è bianco o nero. Un **hotspot** è un pezzo di codice ==sensibile dal punto di vista della sicurezza== che *potrebbe* essere un problema oppure no, ad esempio l'uso di una funzione crittografica o di un cookie. SonarQube non può deciderlo da solo, quindi chiede a una persona di rivederlo e segnarlo come *Safe* o *Fixed*.

### 🧪 Copertura e duplicazioni
La **coverage** indica quanta parte del codice è coperta dai test automatici. Attenzione: ==SonarQube non esegue i test==, legge i report prodotti da altri strumenti durante la build (per Java di solito JaCoCo).
Le **duplicazioni** misurano le righe copiate e incollate.

### 💸 Debito tecnico
È la stima del **tempo necessario per sistemare** tutti i problemi di manutenibilità. Come un debito vero: se non lo paghi, gli interessi crescono e ogni modifica futura costa di più.

### 🆕 Codice nuovo e codice complessivo
SonarQube distingue tra il **codice nuovo** (le modifiche recenti) e il **codice complessivo**. La filosofia di Sonar si chiama *Clean as You Code*: invece di pretendere di ripulire subito tutto il vecchio, ==si esige che almeno il codice nuovo sia pulito==. Così il progetto migliora un po' a ogni modifica.

### 🚦 Quality Gate
È la **soglia di accettazione**: un elenco di condizioni che il progetto deve rispettare per "passare". Il Quality Gate predefinito (*Sonar way*) guarda il codice nuovo e chiede, tra le altre cose, nessuna nuova issue, almeno l'80% di copertura, al massimo il 3% di duplicazioni e tutti gli hotspot revisionati.
Il verdetto è secco: **Passed** ✅ oppure **Failed** ❌.

---

## 🏗️ Come è fatto

Un punto che confonde spesso: ==l'analisi non la fa il server==. A leggere il codice è un programma separato, lo **SonarScanner**, che gira dove si trova il codice, cioè sul nodo Jenkins. Il server riceve solo il **report** e lo elabora.

```
Sviluppatore → git push → GitLab
                            ↓
                  Jenkins (pipeline)
                            ↓
       SonarScanner (legge il codice sul nodo Jenkins)
                            ↓ invia il report
  ┌──────────────── Server SonarQube ────────────────┐
  │  Web Server      interfaccia web + API   (JVM 1) │
  │  Compute Engine  elabora i report        (JVM 2) │
  │  Search          Elasticsearch, ricerche (JVM 3) │
  └────────────────────────┬─────────────────────────┘
                           ↓
                  PostgreSQL (database)
```

1. Lo **scanner** analizza il codice e spedisce il report al server.
2. Il **Compute Engine** lo elabora in background e salva i risultati nel [[⛃ PostgreSQL|database]].
3. Il **Web Server** mostra i risultati nell'interfaccia e calcola il verdetto del Quality Gate.
4. Il server avvisa Jenkins con un [[🪝Webhook]], e la pipeline **prosegue o si ferma** in base al verdetto.

> ℹ️ Il server SonarQube è in realtà ==tre programmi Java distinti==, ognuno con la sua JVM (la macchina virtuale che esegue i programmi Java). Ecco perché le impostazioni Java si configurano separatamente per ciascuno, con variabili dai nomi come `SONAR_WEB_...` per il Web Server e `SONAR_CE_...` per il Compute Engine.

---

## 🎟️ Le edizioni

- **Community**: gratuita e open source. Ha un limite importante: ==analizza solo il ramo principale==, non i branch né le merge request.
- **Developer**, **Enterprise**, **Data Center**: a pagamento, aggiungono analisi dei branch, più linguaggi, report e alta affidabilità.

Dal 2025 l'edizione gratuita si chiama **Community Build** e usa una numerazione anno.mese (25.x, 26.x...). La versione 10.x che usiamo noi è del 2024, precedente a questo cambio.

---

## ⎈ La nostra installazione

SonarQube gira sul cluster [[👨‍✈️Kubernetes]], nel namespace `sonarqube`, installato con [[⎈Helm]] (release `sonarqube`, chart `sonarqube-10.7.0_3598`). L'immagine è `sonarqube:10.7.0-community`, che porta con sé ==Java 17==.

Nel namespace ci sono questi pod:

- **`sonarqube-sonarqube-0`**: il server vero e proprio. Il suffisso `-0` indica che è gestito da uno **StatefulSet**, cioè un pod con identità stabile e un disco tutto suo, perché SonarQube deve conservare dei dati tra un riavvio e l'altro.
- **`sonarqube-postgresql-0`**: il database.
- **`postgres-backup-sonarqube-...`**: le esecuzioni del **backup del database**, lanciate a intervalli regolari da un CronJob (lo stesso concetto di [[Crontab]], ma in Kubernetes). Lo stato `0/1 Completed` ==non è un errore==: il pod ha fatto il backup ed è terminato.

Comandi in sola lettura utili per dare un'occhiata (in PowerShell `grep` non esiste: si usa `Select-String`):

```powershell
kubectl get pods -n sonarqube                                  # stato dei pod
kubectl get statefulset,cronjob -n sonarqube                   # chi gestisce i pod
kubectl logs sonarqube-sonarqube-0 -n sonarqube --tail=50      # ultime righe di log del server
kubectl get statefulset sonarqube-sonarqube -n sonarqube -o jsonpath='{.spec.template.spec.containers[*].image}'   # versione dell'immagine
```

> ℹ️ `helm list -n sonarqube` potrebbe non funzionare con un accesso in sola lettura: Helm salva lo stato delle release dentro dei **Secret** di Kubernetes, che di solito sono esclusi dai permessi di sola visualizzazione.

---

## 🚨 Il caso Java4Shell (novembre 2026)

Il 18/11/2026 Adriano ha inoltrato al team l'advisory di Sonar *"SonarQube security advisory: Java4Shell workaround"*. Ecco il contesto per capirlo.

### 🧬 Cos'è Java4Shell
È la vulnerabilità **CVE-2026-114938** ([[CVE e vulnerabilità|CVSS]] 9.2, *Critical*). Si trova nel **decodificatore Base64** di Java, a partire da OpenJDK 17.0.6.
Il **Base64** è un modo per trasformare dati binari in semplice testo, e si usa ovunque: credenziali di accesso HTTP, token, allegati email. Per andare più veloce, Java usa una versione "accelerata" del decodificatore che sfrutta delle istruzioni speciali dei processori x86-64 (**AVX-512**). ==In quella versione accelerata c'è il difetto==: una stringa Base64 malformata ad arte può corrompere la memoria e permettere a un attaccante di **eseguire codice da remoto**. I server con processore ARM non sono colpiti.

### 🏚️ Perché tocca SonarQube
==Non è un bug di SonarQube==, è un bug di Java. Ma SonarQube è scritto in Java e gira su Java 17, quindi eredita il problema. È come una crepa nelle **fondamenta** di un palazzo: non è colpa di chi abita all'ultimo piano, ma riguarda anche lui. 🏢
Per lo stesso motivo il problema riguarda anche gli **SonarScanner** sui nodi Jenkins, che sono programmi Java con un proprio runtime.

### 🩹 Il workaround
In attesa della versione corretta, Sonar consiglia un'impostazione della JVM che ==spegne il decodificatore accelerato== e torna a quello normale. Richiede un **riavvio**, perché le opzioni Java si leggono solo all'avvio, e secondo Sonar non pesa sulle prestazioni. Va applicato ==senza aspettare di verificare la CPU== dei nodi.

Su un'installazione Helm come la nostra il flusso è:

1. Aggiungere le opzioni nel file dei **values**, con le variabili `SONAR_WEB_JAVAADDITIONALOPTS` e `SONAR_CE_JAVAADDITIONALOPTS`.
2. Applicare con `helm upgrade`, che crea una nuova **revision** (con possibilità di rollback ⏪).
3. Il pod si riavvia con le nuove opzioni.

> ⚠️ Occhio alla differenza tra le variabili: le `..._JAVAOPTS` ==sostituiscono== le opzioni Java predefinite (memoria compresa), mentre le `..._JAVAADDITIONALOPTS` ==si aggiungono==. Per un flag di mitigazione si usano le seconde. Nella nostra installazione le `..._JAVAOPTS` esistono ma sono vuote.

### 📌 Stato (19/11/2026)
Il workaround **non è ancora stato applicato**. Lo applicano i sistemisti: le opzioni esatte sono nel post sul forum Community di Sonar linkato nell'email. La correzione definitiva arriverà con un aggiornamento di SonarQube, che per noi significa anche il salto dalla 10.7 alla Community Build attuale.

---

## 🧠 In una frase

> **SonarQube** = correttore di bozze automatico del codice: lo **scanner** legge, il **server** giudica, il **Quality Gate** decide se il codice può proseguire nella pipeline. 🔍📚🚦

##### Approfondimenti:
https://docs.sonarsource.com/sonarqube-community-build/
https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching
https://feedly.com/cve/CVE-2026-114938
