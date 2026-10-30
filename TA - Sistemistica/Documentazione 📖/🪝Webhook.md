🪝 Un **webhook** è il modo con cui un'applicazione **avvisa automaticamente** un'altra quando succede qualcosa. Invece di essere interrogata di continuo, è lei a "bussare": manda una richiesta HTTP (di solito una `POST` con dentro un JSON) a un indirizzo stabilito, nel momento esatto in cui l'evento accade. ⚡

Per questo viene chiamato anche **"API al contrario"** o **callback HTTP**: con una normale API sei tu che chiedi, con un webhook è il servizio che chiama te.

---

## 🍕 L'analogia della pizza

Hai ordinato una pizza e vuoi sapere quando arriva. Hai due strade:

- **Polling** 📞: chiami la pizzeria ogni 2 minuti. "È pronta?" "No." "E adesso?" "No." "E adesso?"... Tempo perso per entrambi, e magari scopri che era pronta da un minuto.
- **Webhook** 🔔: lasci il tuo indirizzo e aspetti tranquillo. Quando la pizza è pronta, il fattorino **suona al campanello**.

L'indirizzo che lasci è l'**URL del webhook**, il campanello è la **richiesta HTTP** e la pizza consegnata è il **payload**, cioè i dati sull'evento. 🍕

---

## ⚙️ Come funziona

1. Il servizio che ascolta (es. [[🫖Jenkins|Jenkins]]) espone un **URL** pronto a ricevere chiamate.
2. Nel servizio che genera gli eventi (es. GitLab) si **registra quell'URL** e si scelgono gli **eventi** che interessano: push, tag, merge request...
3. Quando l'evento accade, GitLab invia una **POST** all'URL con un **JSON** che descrive cosa è successo.
4. Chi riceve legge il JSON e **reagisce**: avvia una build, manda una notifica, scrive un log.
5. Risponde con un codice **HTTP 2xx** per dire "ricevuto". Se non risponde o restituisce un errore, molti servizi **riprovano** più tardi.

---

## 🏭 Il caso della nostra catena di build

In [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build|Riunione]] si è detto che tutta la catena CI/CD si basa sul **push del tag** e che il webhook è l'evento che scatena la build. In pratica:

> 👨‍💻 lo sviluppatore pusha un tag → 🦊 GitLab invia il webhook (evento *Tag push*) → 🫖 Jenkins multibranch riceve la chiamata → 🔨 parte la build

Questo spiega anche il **problema dei tag cross-branch**. Il JSON che GitLab invia per un tag contiene il nome del tag e il commit, ma **non il branch**, perché in Git un tag è legato a un commit e non a un ramo:

```json
{
  "object_kind": "tag_push",
  "ref": "refs/tags/v2.3.1",
  "checkout_sha": "a1b2c3d4...",
  "project": { "name": "mia-app" }
}
```

Ecco perché "al Jenkinsfile arriva solo il tag". 💡 Un'idea da valutare: nel Jenkinsfile si può controllare se il commit del tag **fa parte del ramo dev**, ad esempio con `git merge-base --is-ancestor <commit> origin/dev`, e fermare la build in caso contrario.

> 🏠 **Altri webhook già in casa:** [[🔔Alertmanager|Alertmanager]] e [[👀Zabbix|Zabbix]] possono inviare gli alert a Elasticsearch tramite webhook (vedi [[Integrazione in ELK Stack di Zabbix, Prometheus e Falco]]), e [[🧠Tactical RMM|Tactical RMM]] può mandare notifiche verso sistemi esterni allo stesso modo.

---

## 🔐 Sicurezza: il campanello non deve suonarlo chiunque

Un URL di webhook è un indirizzo raggiungibile che **avvia azioni**: se qualcuno lo scopre, potrebbe far partire build o inviare dati falsi. Le contromisure principali:

- 🔑 **Token segreto**: si configura un segreto condiviso che il mittente allega a ogni chiamata (GitLab lo invia nell'header `X-Gitlab-Token`), e chi riceve **scarta** tutto ciò che non lo contiene.
- ✍️ **Firma HMAC**: alcuni servizi, come GitHub, **firmano** il contenuto della richiesta; chi riceve ricalcola la firma e verifica che il messaggio non sia stato alterato.
- 🔒 **Solo HTTPS**, così token e dati non viaggiano in chiaro.
- 🧱 **Limitare gli IP** da cui si accettano chiamate, quando possibile.
- 🔁 **Idempotenza**: siccome i mittenti riprovano, lo stesso evento può arrivare due volte. Chi riceve deve accorgersene e non lanciare, ad esempio, due build identiche.

---

## 🧠 In una frase

> **Webhook** = "non chiamarmi, ti chiamo io" 📞: quando succede qualcosa, un servizio bussa alla porta di un altro con una POST e un JSON, e quello reagisce. Nella nostra pipeline è il campanello che fa partire Jenkins a ogni tag. 🔔🔨

*Vedi anche:* [[🫖Jenkins|Jenkins]] · [[🦊Ecosistema Git]] · [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build]]
