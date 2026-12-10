

13 nov 2026 · @Federico

## Sintesi

Sul cluster TA_K8S_Svil sono emersi tre problemi seri, tutti rilevati con comandi in sola lettura. In ordine di priorità:

1. **12 endpoint di database e strumenti interni raggiungibili da Internet senza restrizioni IP**: MySQL (prod, preprod, collaudo, default), PostgreSQL, MongoDB, Kafka, Jenkins su HTTP e la console web di ActiveMQ. Il 17/11/2026 la raggiungibilità è stata **confermata dall'esterno** per 11 endpoint su 11 testati.
2. **L'utenza di sola lettura assegnata al SOC non è di sola lettura**: può leggere tutti i Secret del cluster e accedere alle API dei kubelet (`nodes/proxy`).
3. **16 nodi su 16 hanno un kernel vulnerabile alla CVE-2026-98432** (5.15.0-185, la correzione parte dalla 5.15.0-203).

La CVE-2026-123158 (sshole, OpenSSH su Alpine) non riguarda il cluster: nessun servizio espone SSH.

## Contesto e metodo

La verifica è partita dalla CVE-2026-98432 (kernel Linux, CVSS 9.8) segnalata da Adriano, per capire quali sistemi TA sono esposti. Dopo le VM su OVH (9/11/2026) sono stati controllati i nodi Kubernetes e, per completezza, i servizi pubblicati dal cluster.

- **Accesso usato**: kubeconfig personale fornito da Adriano, utente `federico`, gruppo `view`, autenticazione con certificato client X.509.
- **Perimetro**: solo il cluster `TA_K8S_Svil`, l'unico visibile con questo kubeconfig.
- **Comandi**: solo `kubectl get`, `kubectl auth whoami` e `kubectl auth can-i`.
- **Cosa non è stato fatto**: nessun Secret letto, nessun accesso ai kubelet, nessuna scansione di porte. Il 17/11/2026 è stata aggiunta solo una verifica di raggiungibilità TCP dei servizi esposti, senza login (vedi Rilievo 1).

## Rilievo 1: servizi esposti su Internet

Dei 15 servizi pubblicati fuori dal cluster, 12 non hanno alcuna restrizione sugli IP sorgente a livello Kubernetes. Solo Traefik (l'ingresso web) è normale che sia aperto; gli altri sono database e strumenti interni.

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|Namespace|Servizio|Tipo|IP pubblico|Porta|Restrizione IP|
|prod|mysql|LoadBalancer|54.36.117.54|3306|nessuna|
|preprod|mysql|LoadBalancer|54.36.117.253|3306|nessuna|
|collaudo|mysql-collaudo|LoadBalancer|51.89.117.236|3306|nessuna|
|default|mysql|LoadBalancer|135.125.245.95|3306|nessuna|
|default|postgresql-lb|LoadBalancer|135.125.247.207|5878|nessuna|
|mongodb|my-mongodb|LoadBalancer|57.129.111.7|27017|nessuna|
|kafka|my-cluster-kafka-external-bootstrap|LoadBalancer|51.89.10.58|9092|nessuna|
|kafka|my-cluster-brokers-external-0, 1, 2|LoadBalancer|51.195.99.197, 135.125.143.48, 57.129.92.146|9092|nessuna|
|devops-tools|jenkins-service|LoadBalancer|57.129.22.99|8080 (HTTP)|nessuna|
|alfresco|acs-activemq-web-console|NodePort|tutti i nodi|32529|nessuna|
|preprod|postgresql|LoadBalancer|57.129.91.72|5432|51.68.89.207/32|
|mongodb-preprod|my-mongodb|LoadBalancer|57.129.92.53|27017|51.68.89.207/32|
|kube-system|traefik|LoadBalancer|135.125.245.110|80, 443|nessuna (atteso)|

**Perché è un rischio.** Un database raggiungibile da tutta Internet subisce tentativi continui di accesso con password deboli o rubate, ed è colpito subito da ogni nuova vulnerabilità del software. Jenkins su HTTP trasmette in chiaro credenziali e token. La console ActiveMQ è aperta sulla porta 32529 di ogni nodo.

**Verifica lato OVH (17/11/2026).** Il dubbio su un possibile filtro a monte è stato chiarito:

- I load balancer sono **Public Cloud Load Balancer (Octavia)**: il servizio `mysql` di prod ha le annotazioni `loadbalancer.openstack.org/*` e il cluster è alla versione 1.32, dove Octavia è il default.
- Con Octavia il filtro sugli IP sorgente si imposta con `loadBalancerSourceRanges`, che diventano i CIDR consentiti del listener. Nello `spec` dei servizi esposti questo campo **non c'è**.
- Nel pannello OVH (Network, Load Balancer) ogni servizio ha il suo load balancer `kube_service_o7q153_*`. La pagina del listener non mostra i CIDR consentiti (sono visibili solo da Horizon, non consultato).
- La rete associata al cluster risulta **Pubblico** (nessun vRack).

**Verifica dall'esterno (17/11/2026, pomeriggio).** Test di sola connessione TCP (`Test-NetConnection`, nessun login) dalla postazione di Federico, verso gli endpoint del Rilievo 1. I due servizi di preprod con restrizione IP sono stati inclusi come controllo.

| Servizio | IP | Porta | Raggiungibile |
|---|---|---|---|
| prod mysql | 54.36.117.54 | 3306 | **sì** |
| preprod mysql | 54.36.117.253 | 3306 | **sì** |
| collaudo mysql | 51.89.117.236 | 3306 | **sì** |
| default mysql | 135.125.245.95 | 3306 | **sì** |
| default postgresql-lb | 135.125.247.207 | 5878 | **sì** |
| mongodb | 57.129.111.7 | 27017 | **sì** |
| kafka bootstrap | 51.89.10.58 | 9092 | **sì** |
| kafka broker 0 | 51.195.99.197 | 9092 | **sì** |
| kafka broker 1 | 135.125.143.48 | 9092 | **sì** |
| kafka broker 2 | 57.129.92.146 | 9092 | **sì** |
| jenkins | 57.129.22.99 | 8080 | **sì** |
| *controllo*: preprod postgresql | 57.129.91.72 | 5432 | no (atteso) |
| *controllo*: preprod mongodb | 57.129.92.53 | 27017 | no (atteso) |

**Esito: 11 endpoint su 11 sono raggiungibili da Internet.** I due controlli danno esito negativo, quindi il test distingue correttamente un servizio filtrato da uno aperto e `loadBalancerSourceRanges` funziona quando è impostato. Non sono stati testati la console ActiveMQ (serve l'IP di un nodo) e i servizi del cluster pentest.

**Altri elementi emersi dal pannello OVH.**

- Esistono load balancer con prefisso `kube_service_vnkp07_*` (regione SBG5) per `databases_postgres-pentest` e `databases_mongodb-pentest`: con ogni probabilità il cluster `ta-pen-test`, non visibile con il kubeconfig attuale. Sono database con IP pubblico, da verificare.
- Il load balancer `kube_service_o7q153_devops-tools_jenkins-service` è in stato operativo **errore** (di solito il controllo di salute verso il servizio fallisce).

> ℹ️ Questo rilievo coincide con il punto "Database raggiungibili da Internet" della riunione del [[Riunione aggiornamento Nis2|17/11/2026 con Elios]].

**Nota.** L'unico IP autorizzato sui due servizi protetti, 51.68.89.207, è TA_Server_SIT: una VM CentOS 8 fuori supporto e vulnerabile alla CVE-2026-98432 (vedi Rilievi collegati).

## Rilievo 2: l'utenza SOC non è di sola lettura

L'utenza `federico` (gruppo `view`) ha un permesso di lettura jolly su tutte le risorse, che include i Secret e le API dei kubelet. Il ruolo standard `view` di Kubernetes esclude entrambi.

|   |   |   |
|---|---|---|
|Verifica (`kubectl auth can-i`)|Risultato|Atteso per sola lettura|
|`create pods -A`|no|no|
|`get secrets -A`|**yes**|no|
|`list nodes`|yes|yes|
|`get nodes/proxy`|**yes**|no|

La causa è visibile in `kubectl auth can-i --list`: la regola `*.*` con verbi `get list watch`, cioè lettura su ogni risorsa di ogni gruppo API, comprese quelle create in futuro.

**Perché è un rischio.**

- **Secret**: contengono password dei database, chiavi e token dei ServiceAccount. Kubernetes li esclude dal ruolo `view` proprio perché leggerli permette di agire con i permessi di altri account (escalation di privilegi). Con `list` e `watch` il contenuto si legge comunque.
- **Catena con il Rilievo 1**: chi ha questa credenziale può leggere la password di MySQL di prod e collegarsi da qualsiasi IP.
- **`nodes/proxy`**: la documentazione Kubernetes avverte che `get` su questa risorsa non è sola lettura, perché apre le API del kubelet, che permettono di eseguire comandi nei pod.
- **Revoca**: un certificato client non si può revocare singolarmente; se il file viene sottratto resta valido fino alla scadenza.

Il problema non è chi usa l'utenza ma cosa può fare chi la ottiene. Nessuno di questi permessi è stato usato durante la verifica.

## Rilievo 3: nodi vulnerabili alla CVE-2026-98432

Tutti i 16 nodi del cluster (pool `tanewpool` e `nodepool-6063da28`) hanno Ubuntu 22.04.5 con kernel **5.15.0-185-generic**. Per Ubuntu 22.04 la prima versione corretta è la 5.15.0-203.213, quindi sono tutti vulnerabili.

- **Esposizione**: gli indirizzi dei nodi sono IP pubblici. Il bug si raggiunge con un pacchetto TCP verso qualsiasi porta aperta, senza autenticazione.
- **Impatto**: nel caso peggiore esecuzione di codice come root sul nodo, quindi su tutti i pod che ci girano; nel caso più probabile un crash del nodo.
- **Aggiornamento**: il sistema operativo dei nodi è gestito da OVH. Serve un'immagine dei nodi con il kernel corretto e il rinnovo dei node pool. Alcuni nodi hanno più di 2 anni e il kernel non risulta aggiornato da tempo.
- **Non verificato**: il secondo cluster (`ta-pen-test`, 4 nodi) non è accessibile con il kubeconfig attuale.

## Rilievi collegati: VM su OVH

La verifica del 9/11/2026 sulle 49 istanze del progetto TALab Cloud aveva già individuato VM vulnerabili senza patch possibile. La classificazione si basa sull'immagine OVH; è confermata sul campo solo per GitLab.

|                                                    |                                                                                                                          |                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| Gruppo                                             | VM                                                                                                                       | Stato CVE-2026-98432                              |
| Ubuntu 25.04 (fuori supporto da gennaio 2026)      | GitLab, TA_sonar_jenkins, TA_DockerRegi_Test, Server_HSP_MarioVeniero                                                    | vulnerabili, nessuna patch                        |
| Ubuntu 23.04 (fuori supporto)                      | TA_Server_OpenVas                                                                                                        | vulnerabile, nessuna patch                        |
| CentOS 8 (fuori supporto dal 2021)                 | TA_ParthenopePlacement, TA_Server_SIT, TA_Server_Gerri, TA_Server_ASLCaserta, TA_Server_Sviluppo_2, TA_Server_Collaudo_1 | vulnerabili, nessuna patch                        |
| Ubuntu 22.04, 24.04, 26.04, Debian 12, AlmaLinux 8 | TA_Tactical, TA_Nagios, Pascale_Collaudo_2025, TA_Server_SVN, VM_Antonio_BeB, OpenVas_Real, Pascale_SchedediValutazione  | vulnerabili, patch disponibile                    |
| CentOS 7 (fuori supporto da giugno 2024)           | 11 VM                                                                                                                    | non colpite da questa CVE, ma senza aggiornamenti |

**GitLab (verificato)**: kernel 6.14.0-37-generic, nessun listener MPTCP, 5 porte aperte su Internet (22, 80, 443, 5050, 8060), nessun firewall di host salvo fail2ban su SSH, nessun Docker. La porta 8060 (stato di nginx) non dovrebbe essere pubblica.

**TA_Server_SIT** merita attenzione doppia: è CentOS 8 vulnerabile ed è l'unico IP autorizzato ad accedere a PostgreSQL di preprod e MongoDB di preprod.

## Esito negativo: sshole (CVE-2026-123158)

Il cluster non è esposto a sshole. La falla colpisce solo server OpenSSH su sistemi basati su musl (tipicamente Alpine) senza PAM, ed è già sfruttata attivamente.

- Nessun servizio espone la porta 22.
- Le uniche immagini Alpine sono Zabbix (agent e proxy) e `alpine/socat` nel pod `wireguard-test`: nessuna fa girare un server SSH.
- Le VM OVH usano glibc (Ubuntu, Debian, AlmaLinux, CentOS), quindi non sono colpite.
- Adriano ha confermato che l'accesso "tramite proxy" passa da kubectl, non da un bastion SSH.

## Domande aperte per i sistemisti

- ~~C'è un filtro a monte lato OVH sui load balancer dei database?~~ Chiarito il 17/11/2026: no, gli endpoint sono raggiungibili da Internet (vedi Rilievo 1).
- I load balancer `vnkp07` del cluster pentest (PostgreSQL e MongoDB) devono essere pubblici?
- Perché il load balancer di Jenkins è in stato "errore"?
- Chi deve raggiungere da fuori ciascun servizio esposto, e da quali IP?
- Perché il gruppo `view` ha la lettura jolly `*.*`? Lo usano anche altre utenze?
- Come vengono aggiornati i nodi Kubernetes, e OVH ha già un'immagine con il kernel corretto?
- Chi gestisce il cluster `ta-pen-test` e a cosa serve?
- Il namespace `prod` nel cluster chiamato "Svil" è una scelta voluta?
- Il pod `wireguard-test` (namespace `infrastructure`) serve ancora?
- Dove si trova TA_Server_Moodle (51.75.15.9), presente nell'inventario ma non nel progetto OVH?

## Azioni proposte

Le azioni sono proposte del SOC; la decisione e l'esecuzione spettano ai sistemisti.

|   |   |   |
|---|---|---|
|Priorità|Azione|Rilievo|
|Alta|Limitare i servizi esposti agli IP che ne hanno bisogno (`loadBalancerSourceRanges`) oppure renderli interni (`ClusterIP`) e accedervi via VPN o `kubectl port-forward`|1|
|Alta|Sostituire la lettura jolly con il ruolo standard `view` più la sola lettura dei nodi; se il gruppo è condiviso, rivedere chi lo usa|2|
|Alta|Aggiornare i nodi a un'immagine con kernel corretto tramite OVH|3|
|Media|GitLab: regola nftables prima in modalità solo conteggio, poi attiva; pianificare la migrazione a Ubuntu 26.04 LTS|Collegati|
|Media|CentOS 8 e Ubuntu 25.04/23.04: migrare a una versione supportata o dismettere, partendo da TA_Server_SIT|Collegati|
|Media|Valutare l'autenticazione OIDC per gli accessi personali al cluster|2|
|Bassa|Chiudere la porta 8060 di GitLab e rimuovere `wireguard-test` se non serve|Collegati|

## Concetti chiave

- **RBAC**: il sistema di permessi di Kubernetes. Un _ruolo_ elenca le azioni permesse, un _binding_ lo assegna a un utente o a un gruppo. I permessi si sommano e non esistono regole di divieto.
- **Ruolo `view`**: ruolo predefinito di sola lettura. Esclude volutamente i Secret.
- **Secret**: oggetto che custodisce dati sensibili come password, chiavi e token.
- **ServiceAccount**: identità usata dai programmi nel cluster. Il suo token, se letto, permette di agire con i suoi permessi.
- **LoadBalancer e NodePort**: tipi di servizio che rendono un'applicazione raggiungibile fuori dal cluster, il primo con un IP pubblico dedicato, il secondo su una porta di ogni nodo.
- **`loadBalancerSourceRanges`**: elenco degli IP autorizzati a collegarsi a un servizio LoadBalancer. Se manca, accetta tutti.
- **Kubelet e `nodes/proxy`**: il kubelet è l'agente su ogni nodo che avvia i container. L'accesso alle sue API tramite `nodes/proxy` consente anche di eseguire comandi nei pod.
- **Certificato client X.509**: credenziale in un file. Chi possiede il file si autentica; non si può revocare singolarmente prima della scadenza.

## Fonti

- [Kubernetes: Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/), ruoli predefiniti e motivo dell'esclusione dei Secret da `view`
- [Kubernetes: RBAC Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/), minimo privilegio, permessi jolly, Secret, `nodes/proxy`
- [Kubernetes: Hardening Guide, Authentication Mechanisms](https://kubernetes.io/docs/concepts/security/hardening-guide/authentication-mechanisms/), limiti di certificati e token, raccomandazione OIDC
- [OVHcloud: Configuring the OIDC provider on Managed Kubernetes](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/configure-oidc-provider)
- [Ubuntu Security: CVE-2026-98432](https://ubuntu.com/security/CVE-2026-98432)
- [ma.ttias.be: which Linux kernels are still vulnerable](https://ma.ttias.be/linux-cve-2026-98432-vulnerable-kernels/), versioni corrette e regola nftables
- [IlSoftware: Falla critica CVE-2026-98432](https://www.ilsoftware.it/falla-critica-cve-2026-98432-linux-patch-ubuntu/)
- [AlmaLinux: CVE-2026-98432 patched kernels](https://almalinux.org/blog/2026-10-30-cve-2026-98432/)
- [Detectify: OpenSSH authentication bypass on Alpine Linux](https://blog.detectify.com/product-updates/critical-vulnerability-openssh-authentication-bypass-on-alpine-linux/)
- [Help Net Security: sshole exploited in the wild](https://www.helpnetsecurity.com/2026/11/06/openssh-sshole-cve-2026-123158-exploitation/)
- [Ubuntu Discourse: Ubuntu 25.04 reached End of Life](https://discourse.ubuntu.com/t/ubuntu-25-04-plucky-puffin-reached-end-of-life-on-15th-january-2026/75079)