# Compiletter Generatore

Generatore di **lettere e documenti standard compilabili**. Crea, senza scrivere codice, un file HTML autonomo con campi da riempire, destinatari a spunta con indirizzo già formattato, stampa ed export in Word.

Pensato per chi invia spesso lettere simili (diffide, richieste, comunicazioni a enti o compagnie) e vuole compilare solo i dati che cambiano.

## Come funziona

1. Apri `index.html` nel browser (doppio clic, nessuna installazione, funziona offline).
2. Descrivi il modello in 4 passi.
3. Premi **Genera file HTML**: ottieni una lettera compilabile, un unico file da usare ovunque.

### I passi del generatore

| Scheda | Cosa fai |
|---|---|
| 1. Modello | Nome, titolo del modulo, intestazione dello studio, luogo e data automatica, riga di invio (es. "A MEZZO PEC"), formula "Spett.le", piè di pagina |
| 2. Campi | Definisci i campi da compilare: testo breve, testo lungo, data; opzione MAIUSCOLO e suggerimento |
| 3. Destinatari | Elenco di destinatari con nome spunta, denominazione, indirizzo, CAP e città, PEC. Incolla da Excel o importa da file |
| 4. Testo | Scrivi oggetto e corpo con un editor visuale e inserisci i campi con un clic |
| 5. Progetti | Salva più modelli nel browser, esporta e riapri file JSON, carica un esempio |

A destra c'è sempre un'**anteprima funzionante** del file finale: puoi provare spunte e campi mentre lavori.

### Il file generato

- Spunte multiple per i destinatari, con ricerca e "Deseleziona tutti": gli indirizzi compaiono già formattati in alto a destra nella lettera.
- Campi da compilare che aggiornano il testo in tempo reale (anche se un campo è usato più volte).
- Data di oggi automatica, campi MAIUSCOLO, campi data in formato gg/mm/aaaa.
- Testo modificabile a mano prima di stampare.
- Pulsanti **Stampa**, **Export in Word** (file `.doc`) e **Svuota campi**.
- Nessuna dipendenza esterna: JavaScript puro, funziona senza internet.

## Uso senza installare nulla

- **Locale**: scarica `index.html` e aprilo con Chrome, Edge o Firefox.


## Riaprire e modificare un modello

- **Salva progetto** esporta un file `.json` con tutto il modello.
- Anche un file HTML già generato si può riaprire con **Apri progetto**, per modificarlo.
- Il lavoro in corso viene salvato in automatico nel browser; i modelli con nome si conservano nella scheda *Progetti*.

## Importare un elenco di destinatari

Nella scheda *Destinatari* puoi:

- incollare righe da Excel (colonne separate da tabulazione, punto e virgola o barra verticale: Nome spunta, Denominazione, Indirizzo, CAP e città, PEC);
- importare i destinatari da un file JSON o da un HTML generato in precedenza;
- importare l'elenco dalla vecchia versione di Compiletter (AngularJS), che viene riconosciuta in automatico.

## Privacy

Tutto avviene nel tuo browser. Nessun dato viene inviato a server, non c'è tracciamento e non servono account. I modelli salvati restano nel `localStorage` del tuo browser o nei file che scarichi.

## Note e limiti

- L'export Word produce un documento HTML con estensione `.doc`: Word lo apre, ma può chiedere conferma all'apertura.
- La formattazione del testo usa i comandi dell'editor integrato del browser: si consiglia un browser basato su Chromium (Chrome, Edge) o Firefox.
- Il testo incollato nell'editor viene inserito senza formattazione, per evitare residui da Word o dal web.
- I destinatari e i testi inseriti sono responsabilità di chi li usa: controlla sempre indirizzi PEC e contenuti prima dell'invio.

## Struttura del repository

```
index.html   il generatore (file unico, senza dipendenze)
README.md    questa guida
LICENSE      licenza MIT
```

## Licenza

Distribuito con licenza [MIT](LICENSE): puoi usarlo, modificarlo e ridistribuirlo liberamente, anche per scopi commerciali, mantenendo l'avviso di copyright.
