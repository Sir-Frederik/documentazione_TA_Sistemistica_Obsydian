
 **Helm** è il **gestore di pacchetti di [[👨‍✈️Kubernetes]]**. Se su Ubuntu installi i programmi con `apt` e in Node le librerie con `npm`, su Kubernetes le applicazioni le installi (e aggiorni, e riporti indietro) con Helm. 📦

⛵ *Curiosità nautica:* **Kubernetes** in greco vuol dire "timoniere" e **Helm** in inglese è il "timone". Il timoniere usa il timone per guidare la nave: tutto torna.

---

## 🤯 Il problema che risolve

Per far girare un'applicazione su Kubernetes servono tanti file YAML: il **Deployment** (quali [[🫙Container]] avviare e quante copie), il **Service** (come raggiungerli in rete), la **ConfigMap** (la configurazione), il **Secret** (password e chiavi), l'**Ingress** (come esporli all'esterno)... e tutto questo **per ogni microservizio**.

Ora immagina 20 microservizi e 4 ambienti (dev, collaudo, preprod, produzione). I file sono quasi identici tra un ambiente e l'altro: cambiano solo pochi dettagli, come la versione dell'immagine, il database a cui puntare o il numero di repliche. Copiarli e ritoccarli a mano è la ricetta perfetta per il disastro 🔥: basta un indirizzo sbagliato e la produzione si ritrova a puntare al DB di collaudo.

Helm risolve il problema separando **la struttura** (uguale per tutti) dai **valori** (che cambiano da ambiente ad ambiente).

---

## 🍝 L'analogia della ricetta

Pensa a una **ricetta della pasta al sugo** scritta con degli spazi vuoti: *"cuoci ___ grammi di pasta per ___ persone, formato ___"*.

- La **ricetta con gli spazi vuoti** è il **Chart**, cioè il modello.
- Il **foglietto con le quantità** di stasera è il file dei **Values**.
- Il **piatto servito in tavola** è la **Release**, cioè l'applicazione che gira davvero nel cluster.

Stessa ricetta, foglietti diversi: pranzo per 2 (dev) o cena per 12 (produzione). 🍽️

---

## 🧱 I concetti chiave

### 📦 Chart
È il **pacchetto** Helm: una cartella con dentro tutto il necessario per installare un'applicazione. La struttura tipica è questa:

```
mia-app/
├── Chart.yaml        # carta d'identità: nome, versione, dipendenze
├── values.yaml       # i valori di default
├── templates/        # i file YAML di Kubernetes con gli "spazi vuoti"
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
└── charts/           # eventuali chart "figli" (dipendenze)
```

### 🧩 Template
Sono i normali file YAML di Kubernetes, ma con dei **segnaposto** tra doppie graffe che Helm riempie al momento dell'installazione:

```yaml
# templates/deployment.yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
replicas: {{ .Values.replicaCount }}
```

### 🎛️ Values
Il file `values.yaml` contiene i **valori di default**. Per ogni ambiente si può avere un file che **sovrascrive** solo quello che cambia:

```yaml
# values-collaudo.yaml
image:
  tag: "2.3.1"
replicaCount: 1
database:
  host: mysql-collaudo.interno
```

🎯 È proprio qui che vivono i **puntamenti** di cui si parlava in [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build|Riunione]]: quale database usare, quale versione dell'immagine far salire, quali indirizzi chiamare.

### 🚀 Release
È un'**istanza installata** di un chart nel cluster, con un suo nome. Lo stesso chart si può installare più volte, anche nello stesso cluster, con nomi e values diversi: ad esempio una volta nel namespace di produzione e una volta in quello di hotfix.

### 🕰️ Revision
Ogni volta che aggiorni una release, Helm crea una nuova **revisione** e si ricorda quelle precedenti. Se l'aggiornamento va storto, con un comando torni alla versione di prima. È la macchina del tempo ⏪ che salva le serate.

### 🏪 Repository
È il "negozio" da cui scaricare i chart, proprio come [[🫙 Docker|Docker Hub]] lo è per le immagini. I chart si possono pubblicare anche in un registro OCI, lo stesso tipo di [[🫙 Docker#Docker Registry e Docker Hub|Docker Registry]]   che si usa per le immagini.

---

## 🔢 Due versioni da non confondere

Nel `Chart.yaml` ci sono due numeri che sembrano la stessa cosa ma non lo sono:

- **`version`** è la versione **del chart**, cioè del pacchetto Helm. Cambia quando cambia la struttura o la composizione del pacchetto.
- **`appVersion`** è la versione **dell'applicazione** che contiene, cioè dell'immagine Docker.

È la stessa differenza emersa in riunione tra "la 1.0 del pacchetto" e "il tag del singolo microservizio".

---

## ☂️ L'umbrella chart: un pacchetto, tanti microservizi

Quando un prodotto è fatto di molti microservizi si usa spesso un **umbrella chart** ☂️: un chart "ombrello" che da solo non installa nulla, ma elenca come dipendenze i chart dei singoli microservizi. Ogni microservizio porta il proprio tag e l'ombrello ha la sua versione complessiva.

Probabilmente è il modello del **pacchetto completo** di cui si parlava: la 1.0 del pacchetto Helm raccoglie tutti i microservizi, ciascuno alla sua revisione, e va in produzione tutto insieme.

> 💡 Quando in riunione si parla di **"Helm file"** ci si riferisce probabilmente ai **values per ambiente**, oppure a **Helmfile**, uno strumento che sta sopra Helm e descrive in un unico file quali release installare in un ambiente, con quali versioni e quali values. In entrambi i casi l'idea è la stessa: dichiarare *cosa* deve girare *dove*.

---

## ⌨️ I comandi che servono davvero

```bash
helm install mia-app ./mia-app -n collaudo -f values-collaudo.yaml            # prima installazione
helm upgrade --install mia-app ./mia-app -n collaudo -f values-collaudo.yaml  # installa o aggiorna
helm list -n collaudo                                # quali release ci sono nel namespace
helm history mia-app -n collaudo                     # storico delle revisioni
helm rollback mia-app 3 -n collaudo                  # torna alla revisione 3 ⏪
helm template ./mia-app -f values-collaudo.yaml      # mostra lo YAML finale senza installare nulla 👀
helm lint ./mia-app                                  # controlla che il chart sia scritto bene
helm uninstall mia-app -n collaudo                   # rimuove la release
```

`helm upgrade --install` è il preferito delle pipeline come [[🫖Jenkins|Jenkins]], perché funziona sia la prima volta sia per gli aggiornamenti. Il trucco più utile per capire cosa sta succedendo, invece, è `helm template`: ti mostra lo YAML esattamente come arriverà a Kubernetes, con tutti gli spazi vuoti già riempiti.

---

## 🚑 Come si collega al flusso hotfix

Con Helm l'ambiente hotfix diventa molto più facile da immaginare:

1. Il **chart è lo stesso** della produzione, quindi il runtime è identico.
2. Cambia solo il **file dei values**, che punta ai **database dell'ambiente hotfix** invece che a quelli di produzione.
3. Si installa la release nel **namespace di hotfix**:
   ```bash
   helm upgrade --install mia-app ./mia-app -n prod-hotfix -f values-hotfix.yaml
   ```
4. Una volta certificata la patch, si aggiorna il tag nei values di produzione e si fa l'upgrade lì.
5. Per liberare risorse si fa `helm uninstall` della release hotfix, mentre il **namespace resta** pronto per la prossima volta.

Ecco perché la **verifica dei puntamenti** è così importante: un values sbagliato e la patch finisce sul database sbagliato. 😱

---

## 🔐 Occhio ai segreti

I values finiscono quasi sempre su Git, quindi **password e chiavi non vanno mai scritte in chiaro** nei file dei values. Si gestiscono a parte con i **Secret** di Kubernetes o con strumenti dedicati, in linea con quanto deciso in riunione sullo spostamento dei secret su GitLab e K8s.

---

## 🧠 In una frase

> **Helm** = ricetta (**Chart**) + ingredienti (**Values**) → piatto servito nel cluster (**Release**), con la possibilità di tornare al piatto di prima se quello nuovo non convince. ⎈🍝⏪

*Vedi anche:* [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build]]
