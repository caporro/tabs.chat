# tabs.chat · Proposta critica

Valutazione del 20 dicembre 2026 su `main` a `b52eb6e`. La proposta richiede una decisione del maintainer prima di iniziare lo sviluppo.

<a id="c01"></a>

## C01 · P0 · Evitare che la quota del browser cancelli allegati già salvati

**Origine** — [G01 · ADR-001, 007 e 009](ADR-GAPS.md#g01). Il percorso di recupero in [saveState](src/js/persistence.js#L172) può sostituire l'archivio completo con uno ridotto e restituire successo. Anche una modifica alle preferenze può interessare chat precedenti.

**Prova iniziale** — Usare i dati sintetici di [test_agent_context](scripts/test_agent_context.mjs) con due chat, testo, allegati e ragionamento. Conservare una copia leggibile dello stato iniziale. Far rifiutare al finto storage la scrittura completa per quota insufficiente, lasciando spazio alla copia ridotta. Riaprire in una nuova istanza. Confrontare il contenuto con il controllo senza errore.

**Intervento minimo proposto** — Preservare l'ultima copia completa e i dati in memoria. Segnalare che il salvataggio è incompleto, offrire esportazione e un nuovo tentativo dopo aver liberato spazio. Qualsiasi rimozione volontaria deve essere comprensibile e confermata.

**Criteri di chiusura**

1. Senza errori le due chat tornano complete dopo la riapertura.
2. Con quota insufficiente o errore persistente la copia precedente rimane integra. La UI non segnala successo e spiega come recuperare il lavoro.
3. Il backup esportato contiene le modifiche ancora in memoria. Dopo il ripristino dello spazio, riprovare e riaprire conserva contenuti e allegati una sola volta.
4. Conservare la regressione automatica e la prova dell'avviso in un profilo temporaneo, con dati fittizi, senza servizi reali. Rispettare l'esclusione degli agenti effimeri.
