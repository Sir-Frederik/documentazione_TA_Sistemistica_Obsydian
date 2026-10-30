 **Kubernetes** (per gli amici **K8s**, perché tra la *K* e la *s* ci sono 8 lettere 🤓) è la piattaforma che **orchestra i [[Container]]**: decide dove farli girare, li riavvia se cadono, li moltiplica quando c'è traffico e li aggiorna senza disservizi.

Nato in casa **Google** e oggi gestito dalla **CNCF** (Cloud Native Computing Foundation), è diventato lo standard di fatto per far girare applicazioni a microservizi.

Se [[🫙 Docker|Docker]] ti insegna a costruire e avviare **un** container, Kubernetes serve quando ne hai **centinaia** sparsi su tante macchine e non puoi certo badare a ciascuno a mano. 🐑🐑🐑

---

## 🚢 L'analogia del porto

Immagina un enorme **porto commerciale**.

- I **container** sono le scatole standard con dentro le applicazioni.
- I **nodi** sono le **navi** su cui i container vengono caricati: sono le macchine, fisiche o virtuali, che forniscono CPU e RAM.
- Il **control plane** è la **capitaneria di porto** 🏛️: non trasporta nulla, ma decide quale container va su quale nave, controlla che tutto sia al suo posto e interviene quando qualcosa va storto.

Tu non dici alla capitaneria "sposta questo container sulla nave 3". Le dici **cosa vuoi ottenere** ("voglio sempre 3 copie di questa applicazione in funzione") e lei si arrangia per farlo succedere.

---

## 🌡️ Il concetto più importante: lo stato desiderato

Kubernetes funziona come un **termostato**. Tu imposti 21 gradi e non ti interessa *come* la caldaia ci arriva: il termostato misura di continuo la temperatura e, se si discosta, interviene.

Allo stesso modo, in Kubernetes **descrivi lo stato desiderato** in un file YAML (es. "3 repliche del microservizio X, versione 2.3.1"). Kubernetes confronta senza sosta lo stato reale con quello desiderato e corregge le differenze:

- un container va in crash? 🔁 lo riavvia;
- una macchina si spegne? 🚑 sposta i suoi container sulle altre;
- hai cambiato versione nel file? 🔄 aggiorna i container un po' alla volta, senza fermare il servizio.

Questo approccio si chiama **dichiarativo**, ed è il motivo per cui Kubernetes si "aggiusta da solo" (**self-healing**).

---

## 🏗️ Com'è fatto un cluster

### 🧠 Control plane (la capitaneria)
- **API Server**: lo sportello unico. Ogni comando, tuo o di una pipeline, passa da qui.
- **etcd**: il **database** che conserva lo stato di tutto il cluster. È il cuore: se si perde etcd, il cluster perde la memoria.
- **Scheduler**: decide su quale nodo far partire ogni nuovo Pod, in base alle risorse libere.
- **Controller Manager**: l'insieme dei "guardiani" che confrontano stato reale e desiderato e correggono le differenze.

### 💪 Worker node (le navi)
- **kubelet**: l'agente presente su ogni nodo, che riceve gli ordini e avvia i container.
- **kube-proxy**: gestisce la rete, così i servizi si trovano tra loro.
- **Container runtime**: il motore che esegue materialmente i container. Oggi di solito è **containerd**; le immagini costruite con Docker funzionano comunque, perché seguono lo stesso standard (OCI).

> 🏠 **Da noi:** i nodi del cluster sono istanze di [[OVH Cloud]] organizzate in **pool**, mentre le macchine "senza pool" sono server standalone. Il monitoraggio passa da [[👀Zabbix|Zabbix]] e Grafana.

---

## 🧱 Gli oggetti che si incontrano tutti i giorni

### 🫛 Pod
È l'**unità più piccola** di Kubernetes: un involucro che contiene uno (a volte più) container che condividono rete e spazio. I Pod sono **usa e getta**: nascono, muoiono e vengono sostituiti, quindi non bisogna mai affezionarsi a uno in particolare. 🥲

### 📋 Deployment
È l'oggetto con cui dichiari "voglio N copie di questo Pod, con questa immagine". Gestisce le **repliche**, gli **aggiornamenti graduali** (rolling update) e il **rollback** se la nuova versione dà problemi. È il modo standard per far girare i microservizi.

### 🗄️ StatefulSet
Come il Deployment, ma per le applicazioni che hanno **un'identità e dei dati da conservare**, come i database ([[⛃ MySQL|MySQL]], [[⛃ PostgreSQL|PostgreSQL]]). Ogni Pod ha un nome fisso e il suo disco personale.

### 💾 PersistentVolume e PersistentVolumeClaim
Siccome i Pod sono temporanei, i dati vanno salvati **fuori** da loro. Il **PersistentVolume** è lo spazio disco messo a disposizione; il **PersistentVolumeClaim** è la "richiesta" con cui un'applicazione dice "mi servono 10 GB". Se il Pod muore, i dati restano.

### 🔌 Service
I Pod cambiano indirizzo IP ogni volta che rinascono, quindi serve un **indirizzo stabile** per raggiungerli. Il Service fa da centralino ☎️: ha un nome fisso (es. `mysql`) e smista il traffico verso i Pod giusti, ovunque si trovino.

### 🚪 Ingress
È la **porta d'ingresso dall'esterno**: decide, in base al dominio o al percorso, a quale Service mandare le richieste che arrivano da Internet (es. `app.azienda.it` va al frontend, `app.azienda.it/api` al backend). Per funzionare ha bisogno di un **Ingress controller**, cioè il software che applica davvero queste regole; storicamente uno dei più diffusi è basato su [[🌐 Nginx|Nginx]]. La sua evoluzione più moderna si chiama **Gateway API**.

### ⚙️ ConfigMap
Contiene la **configurazione** non sensibile (indirizzi, parametri, file di config) separata dall'immagine. Così la stessa immagine può girare in collaudo e in produzione con configurazioni diverse.

### 🔐 Secret
Come la ConfigMap, ma per i **dati sensibili** (password, token, chiavi).

⚠️ **Attenzione:** di default i Secret sono solo codificati in **base64**, che **non è cifratura**: chiunque riesca a leggerli li decodifica in un attimo. Vanno quindi protetti con permessi stretti ed eventualmente con la cifratura di etcd o strumenti dedicati. Da tenere a mente per il punto della riunione sul portare i secret su K8s.

### 🏘️ Namespace
È una **suddivisione logica** del cluster, come gli appartamenti di un condominio: stesso palazzo, ma ognuno con le sue stanze e le sue chiavi. Si usano per separare **ambienti** (dev, collaudo, preprod, produzione) o progetti, e a ciascuno si possono assegnare permessi e limiti di risorse diversi.

> ⚠️ Cancellare un namespace con `kubectl delete namespace` **elimina tutto quello che contiene**. Ecco perché nel flusso hotfix si eliminano le applicazioni dell'ambiente ma **il namespace resta**.

### ⏰ Job e CronJob
Il **Job** esegue un'attività che deve terminare (es. una migrazione del database); il **CronJob** fa lo stesso a orari prestabiliti, come il [[Crontab]] di Linux (es. un backup notturno).

---

## 🧰 Gli attrezzi intorno

- **kubectl** è lo strumento a riga di comando per parlare con il cluster.
- [[⎈Helm|Helm]] è il gestore di pacchetti che evita di scrivere a mano decine di file YAML per ogni ambiente.
- Il [[🫙 Docker|Docker Registry]] è il magazzino da cui Kubernetes scarica le immagini da far girare.
- [[🫖Jenkins|Jenkins]] costruisce le immagini e le porta nel cluster, chiudendo la catena CI/CD.
- [[🔐 Keycloak|Keycloak]] può gestire il login alle applicazioni che girano nel cluster.

---

## ⌨️ I comandi kubectl che servono davvero

```bash
kubectl config current-context                             # su quale cluster sto lavorando? (controllalo SEMPRE 🙏)
kubectl get namespaces                                     # elenco dei namespace
kubectl get pods -n collaudo                               # i Pod di un namespace
kubectl get all -n collaudo                                # tutto quello che c'è nel namespace
kubectl describe pod nome-pod -n collaudo                  # dettagli ed eventi (ottimo per capire perché non parte)
kubectl logs nome-pod -n collaudo                          # i log del container
kubectl logs -f nome-pod -n collaudo                       # i log in tempo reale
kubectl exec -it nome-pod -n collaudo -- sh                # entrare dentro il container
kubectl apply -f file.yaml                                 # applica lo stato desiderato descritto nel file
kubectl rollout status deployment/mia-app -n collaudo      # come sta andando l'aggiornamento
kubectl rollout undo deployment/mia-app -n collaudo        # torna alla versione precedente ⏪
kubectl scale deployment/mia-app --replicas=3 -n collaudo  # cambia il numero di copie
kubectl port-forward svc/mia-app 8080:80 -n collaudo       # raggiungi un servizio dal tuo PC
```

💡 Il trucco salvavita: **specifica sempre il namespace** con `-n` e controlla il contesto prima di lanciare comandi distruttivi. Un `delete` lanciato sul cluster sbagliato non perdona. 😬

---

## 🩺 Stati dei Pod da riconoscere al volo

- **Running** ✅: tutto bene.
- **Pending** ⏳: Kubernetes non trova un nodo con risorse sufficienti, oppure sta aspettando un disco.
- **CrashLoopBackOff** 🔁: il container parte, va in crash, riparte, va in crash... Si guarda subito `kubectl logs`.
- **ImagePullBackOff** 📦: non riesce a scaricare l'immagine. Di solito il tag è sbagliato o mancano le credenziali per il registro.
- **OOMKilled** 💥: il container ha superato il limite di memoria ed è stato terminato.

---

## 🧠 In una frase

> **Kubernetes** = la capitaneria di porto 🏛️🚢: le dici **cosa** vuoi (quanti container, di che versione, raggiungibili come) e lei lo realizza e lo **mantiene** nel tempo, riavviando, spostando e aggiornando da sola. Un termostato, ma per le applicazioni. 🌡️☸️

*Vedi anche:* [[⎈Helm|Helm]] · [[🔐 Keycloak|Keycloak]] · [[1-04-26  Call con Alessandro- intro kubernetes]] · [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build]]
