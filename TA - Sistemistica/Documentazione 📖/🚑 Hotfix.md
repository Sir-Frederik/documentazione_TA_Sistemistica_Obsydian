🚑 Una **hotfix** è una **correzione urgente** applicata a un software **già in produzione**, per risolvere un problema che non può aspettare il normale ciclo di rilascio: un bug bloccante, una falla di sicurezza, un servizio che non funziona.

Il nome dice tutto: *hot* perché si interviene "a caldo", mentre il sistema è in uso, e *fix* perché si ripara. 🔥🔧

🏥 Pensala come il **pronto soccorso**: il normale sviluppo è la visita programmata, con i suoi tempi; la hotfix è l'intervento d'urgenza, che si fa subito e tocca solo lo stretto indispensabile.

⚠️ **Il nodo** è che nel frattempo il codice in sviluppo (dev) è andato avanti e contiene novità non ancora collaudate. Non si può partire da lì: la correzione va fatta **sulla versione che gira in produzione** e provata in un ambiente identico alla produzione, senza toccare i dati veri.

🧪 Da qui l'idea emersa in [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build|Riunione]]: un **namespace hotfix** su [[Kubernetes]], con lo stesso runtime della produzione ma collegato a database separati. Si stacca un **branch hotfix**, si applica la correzione, la si verifica lì e, una volta certificata, la si porta in produzione con [[⎈Helm|Helm]]. Poi l'ambiente si spegne, e la correzione va riportata anche in dev, altrimenti al rilascio successivo il bug ritorna. 🔁

*Vedi anche:* [[29-10-2026 Hotfix in produzione, registro Docker e sicurezza della catena di build]]
