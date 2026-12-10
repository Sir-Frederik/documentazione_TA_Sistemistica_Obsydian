---
data: 2026-11-17
tipo: resoconto
titolo: Verifica servizi del cluster esposti su Internet
argomento: Rilievo urgente "Database raggiungibili da Internet" emerso nella riunione NIS2 con Elios
tags:
  - resoconto
  - nis2
  - kubernetes
  - ovh
  - sicurezza
---

17 nov 2026 · @Federico

## Sintesi

Nella [[Riunione aggiornamento Nis2|riunione NIS2 di oggi con Elios]] uno dei **rilievi urgenti** da affrontare "senza aspettare la relazione" è stato: ==**database raggiungibili da Internet**==.

Lo stesso giorno ho verificato il punto sul cluster **TA_K8S_Svil**: ==**11 servizi su 11 testati sono raggiungibili da qualsiasi IP su Internet**==, tra cui **MySQL di produzione**. Il rilievo di Elios è quindi **confermato** e il motivo è chiaro: nessun filtro sugli IP sorgente, né lato Kubernetes né lato OVH.

La correzione è semplice e già collaudata: i due servizi di preprod che hanno il filtro impostato risultano correttamente chiusi.

---

##  Collegamento con la riunione NIS2

Il rilievo compare in più punti di quanto presentato da Elios:

- **Rilievi urgenti** (slide "Da affrontare subito"): "Database e cifratura: database raggiungibili da Internet; dati sanitari con cifratura da aggiornare".
- **Roadmap delle competenze**: tra le attività di **breve termine** dell'area *Sistemi e sicurezza* ci sono proprio i "database esposti".
- **Requisiti dei committenti NIS2**: l'area *Accessi, reti e dati* è quella con più lacune (34 requisiti: 19 parziali, 14 non soddisfatti).

Elios ha sottolineato che le misure **vanno dimostrate**, non solo dichiarate. Questo resoconto serve a due cose:

1. è la **prova del rilievo**, con metodo ed evidenze;
2. ripetendo lo stesso test dopo la correzione, diventa la **prova della chiusura** da inserire nel **dossier del fornitore** per i committenti.

> ℹ️ Il dettaglio tecnico completo del cluster è nel [[Resoconto sicurezza cluster TA_K8S_Svil]] (Rilievo 1), aggiornato con questa verifica.

---

##  Come è stata fatta la verifica

La verifica è stata fatta in tre passaggi, ==senza modificare nulla e senza autenticarsi su nessun servizio==.

**1. Configurazione Kubernetes** (sola lettura, `kubectl`)
I servizi esposti usano il **Public Cloud Load Balancer di OVH (Octavia)**: il cluster è alla versione 1.32, dove Octavia è il default, e i servizi hanno le annotazioni `loadbalancer.openstack.org/*`. Con Octavia gli IP autorizzati si impostano con il campo `loadBalancerSourceRanges` del Service. Nei servizi esposti ==questo campo non c'è==, quindi il load balancer accetta connessioni da chiunque.

**2. Pannello OVH** (sola consultazione)
In *Public Cloud → Network → Load Balancer* ogni servizio ha il suo load balancer (`kube_service_o7q153_*`). Il pannello non mostra filtri sugli IP nei listener (sono consultabili solo da Horizon). La rete associata al cluster è **pubblica**.

**3. Test di connessione dall'esterno**
Con `Test-NetConnection` di PowerShell, dalla mia postazione (rete Wi-Fi, senza VPN aziendale), ho verificato se la porta di ogni servizio accetta connessioni. Il test apre solo la connessione TCP: ==nessun login, nessuna lettura di dati==.
Ho incluso come **controllo** i due servizi di preprod che hanno il filtro impostato: se il test è affidabile, devono risultare chiusi.

---

##  Esito

| Servizio | IP pubblico | Porta | Raggiungibile da Internet |
|---|---|---|---|
| MySQL prod | 54.36.117.54 | 3306 | ==**sì**== |
| MySQL preprod | 54.36.117.253 | 3306 | **sì** |
| MySQL collaudo | 51.89.117.236 | 3306 | **sì** |
| MySQL default | 135.125.245.95 | 3306 | **sì** |
| PostgreSQL default | 135.125.247.207 | 5878 | **sì** |
| MongoDB | 57.129.111.7 | 27017 | **sì** |
| Kafka bootstrap | 51.89.10.58 | 9092 | **sì** |
| Kafka broker 0 | 51.195.99.197 | 9092 | **sì** |
| Kafka broker 1 | 135.125.143.48 | 9092 | **sì** |
| Kafka broker 2 | 57.129.92.146 | 9092 | **sì** |
| Jenkins (HTTP) | 57.129.22.99 | 8080 | **sì** |
| *Controllo*: PostgreSQL preprod | 57.129.91.72 | 5432 | no (atteso) |
| *Controllo*: MongoDB preprod | 57.129.92.53 | 27017 | no (atteso) |

**11 servizi su 11 sono aperti a Internet.** I due controlli risultano chiusi: il test distingue correttamente un servizio filtrato da uno aperto, e conferma che il filtro funziona quando viene impostato.

Non testati: la console web di **ActiveMQ** (porta 32529 sui nodi) e i servizi del cluster **pentest**.

### Perché è un rischio

Un database raggiungibile da tutta Internet riceve di continuo tentativi di accesso automatici, con password deboli o rubate, ed è esposto subito a ogni nuova vulnerabilità del software. Jenkins su HTTP trasmette credenziali e token in chiaro. Il rischio è più alto per MySQL di **produzione**, dove ci sono dati reali dei committenti.

C'è anche un legame con il Rilievo 2 del [[Resoconto sicurezza cluster TA_K8S_Svil|resoconto del cluster]]: chi ottiene una credenziale con i permessi attuali del gruppo `view` può leggere le password dei database dai Secret e collegarsi da qualsiasi IP.

---

##  Evidenze

**Test singolo su MySQL di produzione** (17/11/2026, 15:50)

![[Pasted image 20261117155146.png]]

**Test su tutti i servizi esposti, con i due controlli** (17/11/2026, 15:58)

![[Pasted image 20261117155812.png]]

---

##  Altri elementi emersi dal pannello OVH

- Ci sono load balancer con prefisso `kube_service_vnkp07_*` (regione SBG5) per **PostgreSQL e MongoDB del cluster pentest**: anche questi hanno un IP pubblico. Va chiarito se è voluto.
- Il load balancer di **Jenkins** è in stato operativo ==errore==: di solito significa che il controllo di salute verso il servizio fallisce.

---

##  Azioni proposte

Le azioni sono proposte del SOC; decisione ed esecuzione spettano ai sistemisti.

| Priorità | Azione |
|---|---|
| ==Alta== | **MySQL di prod**: chiuderlo per primo |
| Alta | Per i servizi usati solo dentro il cluster: passare a `ClusterIP` e accedere via VPN o `kubectl port-forward` |
| Alta | Per i servizi che devono essere raggiunti da fuori: impostare `loadBalancerSourceRanges` con i soli IP autorizzati, come già fatto per i due servizi di preprod |
| Alta | Sostituire la lettura jolly del gruppo `view`, così i Secret con le password non sono più leggibili |
| Media | Verificare i database del cluster pentest e lo stato di errore del load balancer di Jenkins |

**Informazione necessaria per procedere:** chi deve raggiungere ciascun servizio da fuori, e da quali IP.

---

##  Prossimi passi

- [ ] Segnalare il rilievo ai sistemisti, con Adriano in copia
- [ ] Raccogliere l'elenco di chi deve accedere a ciascun servizio e da quali IP
- [ ] Dopo la correzione, **ripetere lo stesso test** e allegare il nuovo esito a questo resoconto come **prova di chiusura**
- [ ] Riportare l'esito nel resoconto di risposta a Elios

> [!note]- Script per ripetere il test
> ```powershell
> $targets = @(
>   @{N='prod mysql';        IP='54.36.117.54';    P=3306},
>   @{N='preprod mysql';     IP='54.36.117.253';   P=3306},
>   @{N='collaudo mysql';    IP='51.89.117.236';   P=3306},
>   @{N='default mysql';     IP='135.125.245.95';  P=3306},
>   @{N='default postgres';  IP='135.125.247.207'; P=5878},
>   @{N='mongodb';           IP='57.129.111.7';    P=27017},
>   @{N='kafka bootstrap';   IP='51.89.10.58';     P=9092},
>   @{N='kafka broker 0';    IP='51.195.99.197';   P=9092},
>   @{N='kafka broker 1';    IP='135.125.143.48';  P=9092},
>   @{N='kafka broker 2';    IP='57.129.92.146';   P=9092},
>   @{N='jenkins';           IP='57.129.22.99';    P=8080},
>   @{N='CONTROLLO preprod postgres'; IP='57.129.91.72'; P=5432},
>   @{N='CONTROLLO preprod mongodb';  IP='57.129.92.53'; P=27017}
> )
> Get-Date
> foreach ($t in $targets) {
>   $r = Test-NetConnection $t.IP -Port $t.P -WarningAction SilentlyContinue
>   "{0,-28} {1,-16} {2,-6} {3}" -f $t.N, $t.IP, $t.P, $r.TcpTestSucceeded
> }
> ```
> Dopo la correzione, il risultato atteso è `False` su tutte le righe (salvo i servizi per cui è stato autorizzato il proprio IP).
