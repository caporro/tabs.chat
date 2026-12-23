# tabs.chat · Lacune aperte

[Guida operativa](AGENTS.md) · [Proposte critiche](ADR-CRITICAL-TASKS.md)

Consultazione facoltativa. P0 indica un rischio di perdita di dati, P1 priorità alta, P2 media. Le voci G riguardano requisiti obbligatori (MUST). I riscontri riguardano il codice e le prove indicate, senza accessi alla produzione.

## Da adeguare

<a id="g01"></a>

### G01 · P0 · ADR-001, 007 e 009 · Salvataggio parziale con spazio esaurito

Chi salva deve sapere cosa potrà rileggere. [saveState](src/js/persistence.js#L172) al primo errore di quota prova a riscrivere l'archivio eliminando ragionamento e allegati dai messaggi di tutte le chat. Se riesce restituisce lo stesso valore del salvataggio completo. [Le impostazioni](src/js/settings-layout.js#L114) possono quindi mostrare “Saved”. Con archivio sintetico la riapertura ha conservato il testo e perso entrambi i campi. Manca una prova di regressione dedicata alla quota.

**Chiusura** — Simulare quota insufficiente e riaprire lo stato. Conservare i dati precedenti, segnalare l'esito incompleto e provare il recupero dei dati in memoria. [Criteri di accettazione](ADR-CRITICAL-TASKS.md#c01).

<a id="g02"></a>

### G02 · P1 · ADR-001 · I percorsi browser usano direttamente Chrome

[Impostazioni](scripts/test_settings_ui.mjs#L130) e [risorse](scripts/test_build_resources.mjs#L106) avviano Chrome e guidano il browser via protocollo DevTools. I test coprono flussi reali, ma manca Playwright nelle [dipendenze](package.json). Le verifiche end-to-end non hanno quindi l'esecuzione comune prevista.

**Chiusura** — Versionare Playwright e portare progressivamente tutti gli E2E, incluse riapertura, condivisione senza credenziali, provider simulato ed edizioni offline. Documentare l'esecuzione locale e verificare la copertura equivalente prima di ritirare le prove esistenti.

<a id="g04"></a>

### G04 · P1 · ADR-002, 007, 010 e 014 · Il controllo del sito accetta una versione precedente

Dopo l'upload [Release](.github/workflows/release.yml#L67) cerca “tabs.chat” nell'HTML e il codice 308 su www. Anche la vecchia pagina può superare entrambi i controlli. La [build](build.js#L333) inserisce già la versione nell'[interfaccia](src/index.html#L79).

**Chiusura** — Confrontare versione e impronta delle risorse servite con il pacchetto collaudato. Verificare la destinazione del redirect e una funzione con dati sintetici senza chiamate a provider. Provare in isolamento che HTML vecchio o JavaScript inatteso fanno fallire la verifica.

<a id="g05"></a>

### G05 · P1 · ADR-010 · Un nuovo tentativo può sostituire i file di una versione

[Release](.github/workflows/release.yml#L32) confronta tag e manifest e calcola le impronte delle due edizioni. Usa poi `--clobber` anche per una release esistente, senza confrontare le impronte pubblicate. Byte diversi potrebbero circolare con lo stesso identificativo.

**Chiusura** — Simulare un nuovo tentativo con contenuto identico, pubblicazione incompleta e contenuto diverso. Conservare i file già verificati, completare soltanto quelli mancanti e fermarsi se cambia un'impronta. Assegnare una nuova versione alla build diversa.

<a id="g07"></a>

### G07 · P1 · ADR-001, 002 e 010 · Manca il collaudo del pacchetto prima dell'installazione

I test di [interfaccia](scripts/test_settings_ui.mjs#L60) e [risorse](scripts/test_build_resources.mjs#L68) usano build temporanee. La [CI](.github/workflows/ci.yml#L49) genera poi una nuova build per il sito. [Release](.github/workflows/release.yml#L64) estrae l'archivio e avvia l'[upload](deploy/upload.sh#L7) dopo il solo controllo che HTML e JavaScript siano non vuoti. Un pacchetto diverso da quello provato può arrivare su S3.

**Chiusura** — Collegare l'archivio al commit e alla sua impronta, provare in isolamento il sito estratto e distribuire solo i file così verificati, anche in caso di riuso. Dimostrare senza AWS che un archivio alterato o una prova funzionale fallita bloccano l'upload. Allineare la [guida](docs/deployment.md#github-release-automation) al controllo effettivo.

<a id="g06"></a>

### G06 · P2 · ADR-002, 003 e 014 · Recupero con effetti non verificati

La [guida di distribuzione](docs/deployment.md) propone di rieseguire il job fallito e ripristinare tramite upload diretto. [Lo script](deploy/upload.sh) sincronizza con cancellazione e invalida la cache. Se è fallito solo il controllo finale si rischia di ripetere una pubblicazione già conclusa.

**Chiusura** — Allineare guida e procedura al controllo di versione, ricevuta e stato della distribuzione prima del retry. Provare senza AWS i casi di sola verifica, aggiornamento interrotto e ritorno autorizzato mediante tag a un pacchetto compatibile, preservando i dati più recenti nel browser.

## Raccomandazione e riscontri mancanti

- **ADR-001 · SHOULD** — Manca un hook pre-commit versionato. Valutare il richiamo dei controlli rapidi senza build, rete o credenziali. Il controllo manuale rimane necessario.
- **ADR-008 e 009 · Non verificato** — Su profili puliti importare un vecchio archivio sintetico, esportare e riaprire in entrambe le edizioni. Verificare chat, note, allegati, agenti effimeri ed esclusione delle credenziali dalle condivisioni ordinarie. Controllare anche la diagnostica su errore.
- **ADR-002, 010 e 011 · Non verificato** — Nessuna prova sulla distribuzione attiva. In una verifica autorizzata confrontare versione, SHA e impronte con gli artefatti, controllando anche l'abbinamento fra HTML precedente e nuove risorse durante un aggiornamento interrotto.
