---
tags:
  - fondamenti
  - cia
corso: CompTIA Security+ (SY0-801)
fonte: Udemy
---

## 🔺 La triade CIA

> [!note] Definizione
> La **triade CIA** è il modello alla base di tutta la sicurezza delle informazioni. Indica le tre proprietà che i dati e i sistemi devono sempre avere: **Confidentiality, Integrity, Availability**. In italiano si parla di triade **RID**: **Riservatezza, Integrità, Disponibilità**.

![[Pasted image 20261124163440.png|399]]

- **[[Riservatezza]]** (*Confidentiality*): solo chi è autorizzato può vedere i dati.
- **[[Integrità]]** (*Integrity*): i dati restano corretti e completi, e nessuno li modifica senza autorizzazione.
- **[[Disponibilità]]** (*Availability*): i dati e i sistemi sono accessibili quando servono a chi ne ha diritto.

Ogni misura di sicurezza, dal [[Firewall 🔥🧱|firewall]] al backup, serve a proteggere almeno uno di questi tre pilastri. E ogni attacco ne colpisce almeno uno: un furto di dati colpisce la riservatezza, un ransomware colpisce la disponibilità (e spesso anche la riservatezza, vedi [[File monitoring]]), una modifica fraudolenta di un bonifico colpisce l'integrità.

## ➕ Oltre la triade

Alcuni modelli estendono la triade CIA aggiungendo altri due elementi: il **[[Non ripudio|non ripudio]]** (*Non-repudiation*) e l'**[[Autenticazione|autenticazione]]** (*Authentication*). Si parla allora di **CIANA**.

> [!tip] Un equilibrio da trovare
> I tre pilastri vanno bilanciati: un file chiuso in una cassaforte senza chiave è riservatissimo e integro, ma non è più disponibile per nessuno. La sicurezza perfetta che impedisce di lavorare non serve a nessuno. ⚖️
