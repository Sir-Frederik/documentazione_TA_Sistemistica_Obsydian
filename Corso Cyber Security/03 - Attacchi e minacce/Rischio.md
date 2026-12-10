---
tags:
  - attacchi
  - rischio
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## ⚖️ Minacce, vulnerabilità e rischio

L'obiettivo della sicurezza informatica è **impedire che le minacce sfruttino le vulnerabilità** dei nostri sistemi. Per capirlo bene servono tre concetti.

### 👹 Minaccia

> [!note] Definizione
> Una **minaccia** (*threat*) è qualsiasi cosa o persona che abbia il potenziale di causare **danni** a un sistema. È una **possibilità**, non una certezza.

Può essere **intenzionale**, come un attaccante, oppure **non intenzionale**, come un errore umano o un fenomeno naturale (un terremoto o un uragano che distrugge un data center). Un esperto di sicurezza in genere **non può eliminare** una minaccia, ma può **anticiparla** e mettere in atto misure per contenere i danni.

### 🕳️ Vulnerabilità

> [!note] Definizione
> Una **vulnerabilità** è un **punto debole** di un sistema, di un processo o di una persona, che una minaccia può potenzialmente sfruttare.

A differenza delle minacce, le vulnerabilità **sono sotto il nostro controllo**: il compito di chi si occupa di sicurezza è individuarle e correggerle (o porvi rimedio) prima che una minaccia le scopra. Vedi anche [[Vulnerability Assessment]].

### 🎯 Rischio

> [!note] Definizione
> Il **rischio** è la **probabilità** calcolata che una minaccia riesca a sfruttare una vulnerabilità, unita all'**impatto** che ne deriverebbe.

$$
Rischio = Probabilità \times Impatto
$$

![[Pasted image 20261124121224.png|287]]

Lo schema lo mostra bene: il rischio nasce nell'**intersezione** tra **minaccia** e **vulnerabilità**.

> [!important] Ricorda
> Una minaccia da sola non basta a causare danni, e nemmeno una vulnerabilità. È quando le due si incontrano che nasce il rischio. Un ladro in giro con tutte le finestre chiuse, o una finestra aperta in un quartiere senza ladri, non sono un problema: il guaio è quando ci sono tutti e due. 🪟🦹

### 💡 Esempio

Un server web **senza una patch** di sicurezza ed esposto su Internet ha una probabilità altissima di essere attaccato, perché esistono **bot** automatici che scansionano continuamente la rete proprio alla ricerca di queste vulnerabilità. Per l'impatto bisogna considerare cosa contiene il server: se ospita dati dei clienti o altri dati sensibili, l'impatto è alto. Quindi ==**alta probabilità** × **alto impatto** = **rischio alto**==.

Al contrario, se un server con la stessa vulnerabilità non è collegato a Internet (bassa probabilità) e non contiene dati sensibili (basso impatto), a parità di vulnerabilità il rischio è **basso**.

> [!question] Cosa vuol dire "senza patch"?
> Una **patch** è un **aggiornamento** rilasciato dal produttore di un software per correggere un difetto, molto spesso proprio una vulnerabilità di sicurezza. "Un server senza patch" significa quindi un server **non aggiornato**: la vulnerabilità è nota e pubblica (di solito ha già un codice **CVE**), la correzione esiste, ma nessuno l'ha installata. Per un attaccante è come trovare la porta aperta con il cartello "chiavi sotto lo zerbino". 🔑

## 🧮 Gestione del rischio

Un professionista della cybersecurity sa che ogni decisione è una **decisione di gestione del rischio** (*risk management decision*). Budget, personale e tempo sono risorse limitate: non si potranno mai eliminare tutte le minacce e tutte le vulnerabilità, quindi bisogna **dare priorità** alle combinazioni di minacce e vulnerabilità che rappresentano il rischio maggiore.

Davanti a un rischio ci sono **4 opzioni di base**:

1. **Mitigarlo**: introdurre controlli che riducano la probabilità e/o l'impatto (ad esempio installare la patch o mettere un [[Firewall 🔥🧱|firewall]]).
2. **Trasferirlo**: spostarlo su qualcun altro, ad esempio stipulando un'**assicurazione** o tramite l'**outsourcing**.
3. **Evitarlo**: rinunciare all'attività o al processo che comporta quel rischio.
4. **Accettarlo**: decidere consapevolmente che il costo per ridurlo sarebbe più alto dell'impatto potenziale.

> [!info] Cos'è l'outsourcing
> L'**outsourcing** consiste nell'**affidare un servizio a un fornitore esterno** invece di gestirlo internamente: ad esempio far gestire il monitoraggio di sicurezza a un SOC esterno (un **MSSP**, *Managed Security Service Provider*) oppure i server a un provider cloud.
> Attenzione però: trasferendo il rischio si spostano su altri una parte delle **conseguenze** (ad esempio quelle economiche), ma la **responsabilità** verso clienti e autorità resta all'azienda. Se il fornitore viene attaccato e i tuoi dati finiscono online, la figuraccia resta comunque tua. 😬

---

## APPUNTI

