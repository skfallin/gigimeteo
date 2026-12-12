<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h3 align="center">Stazione Meteo Montenero</h3>

  <p align="center">
    Dashboard meteo per la stazione di Montenero con frontend statico, pipeline Python e aggiornamento live su richiesta, pronta sia in locale sia su Vercel.
    <br />
    <a href="#informazioni-sul-progetto"><strong>Esplora la documentazione »</strong></a>
    <br />
    <br />
    <a href="https://github.com/skfallin/gigimeteo/issues/new?labels=bug">Segnala un bug</a>
    &middot;
    <a href="https://github.com/skfallin/gigimeteo/issues/new?labels=enhancement">Richiedi una funzionalità</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Indice</summary>
  <ol>
    <li>
      <a href="#informazioni-sul-progetto">Informazioni sul progetto</a>
      <ul>
        <li><a href="#modalità-operative">Modalità operative</a></li>
        <li><a href="#architettura">Architettura</a></li>
        <li><a href="#come-funziona-ricarica">Come funziona Ricarica</a></li>
        <li><a href="#storage">Storage</a></li>
        <li><a href="#tecnologie-usate">Tecnologie usate</a></li>
      </ul>
    </li>
    <li>
      <a href="#per-iniziare">Per iniziare</a>
      <ul>
        <li><a href="#prerequisiti">Prerequisiti</a></li>
        <li><a href="#installazione">Installazione</a></li>
      </ul>
    </li>
    <li>
      <a href="#utilizzo">Utilizzo</a>
      <ul>
        <li><a href="#configurazione-frontend">Configurazione frontend</a></li>
        <li><a href="#endpoint-api">Endpoint API</a></li>
        <li><a href="#deploy-su-vercel">Deploy su Vercel</a></li>
        <li><a href="#github-pages-e-note-operative">GitHub Pages e note operative</a></li>
      </ul>
    </li>
    <li><a href="#piano-di-sviluppo">Piano di sviluppo</a></li>
    <li><a href="#contribuire">Contribuire</a></li>
    <li><a href="#licenza">Licenza</a></li>
    <li><a href="#contatti">Contatti</a></li>
    <li><a href="#ringraziamenti">Ringraziamenti</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## Informazioni sul progetto

[![Schermata di Stazione Meteo Montenero][product-screenshot]](https://github.com/skfallin/gigimeteo)

Stazione Meteo Montenero raccoglie le rilevazioni meteorologiche da MeteoProject e le presenta in una dashboard web statica con valori istantanei (temperatura, vento, direzione, umidità, pressione, pioggia) e grafici interattivi su più intervalli temporali. Il progetto gira in locale tramite un server Python integrato, oppure su Vercel con funzioni Python serverless e archiviazione persistente su Vercel Blob.

### Modalità operative

Il progetto prevede due configurazioni di esecuzione:

1. Modalità locale: il frontend è servito da [`backend_server.py`](backend_server.py), gli snapshot vengono letti e scritti in `data/` e il pulsante `Ricarica` invoca `POST /api/refresh`.
2. Modalità Vercel: il frontend statico viene pubblicato sul deploy Vercel, le API Python girano sotto `api/` e gli snapshot persistono su Vercel Blob anziché sul filesystem del deploy. Premendo `Ricarica`, il backend scarica nuovi dati dalla sorgente e il risultato rimane disponibile anche dopo il ricaricamento della pagina e nelle invocazioni successive.

### Architettura

- [`update_data.py`](update_data.py): scarica il CSV da MeteoProject, tenta il trigger dell'archivio, valida il payload e genera `latest.csv`, `series.json` e `status.json`.
- [`meteopuzzo_backend.py`](meteopuzzo_backend.py): gestisce l'aggiornamento live, il lock locale, lo stato dell'operazione e il payload API condiviso.
- [`meteopuzzo_storage.py`](meteopuzzo_storage.py): astrazione dello storage che usa `data/` in locale e Vercel Blob in produzione.
- [`meteopuzzo_runtime.py`](meteopuzzo_runtime.py): seleziona il backend adatto all'ambiente locale o al runtime Vercel.
- [`backend_server.py`](backend_server.py): server HTTP locale per sviluppo e debug.
- [`api/dashboard.py`](api/dashboard.py), [`api/refresh.py`](api/refresh.py), [`api/health.py`](api/health.py), [`api/refresh_status.py`](api/refresh_status.py), [`api/cron_refresh.py`](api/cron_refresh.py): funzioni Python serverless usate da Vercel.
- [`script.js`](script.js): frontend della dashboard; interroga `GET /api/dashboard` quando trova un backend live e ripiega su `data/*.json` se il backend non risponde.
- [`vercel.json`](vercel.json): configurazione di Vercel con durata massima delle funzioni, rewrite degli endpoint, header di sicurezza e cron ogni 15 minuti.

### Come funziona Ricarica

Quando l'utente preme `Ricarica`, il flusso segue sette passaggi:

1. Il frontend invia `POST /api/refresh`.
2. Il backend contatta MeteoProject e scarica il CSV più recente.
3. La pipeline rigenera `latest.csv`, `series.json` e `status.json`.
4. In locale i file vengono salvati in `data/`.
5. Su Vercel gli stessi artefatti vengono pubblicati su Vercel Blob.
6. Il frontend rilegge `GET /api/dashboard`.
7. L'interfaccia mostra avanzamento, esito e stato tra «nuovo dato», «fonte invariata» o «errore».

### Storage

In locale lo storage usa il filesystem nella directory `data/`. Su Vercel gli snapshot vengono invece salvati su Vercel Blob perché le Vercel Functions hanno un filesystem effimero e non condiviso tra invocazioni. Il prefisso Blob predefinito è `meteopuzzo/<VERCEL_ENV>` e può essere sovrascritto tramite `METEOPUZZO_BLOB_PREFIX`.

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

### Tecnologie usate

* [![Python][Python-badge]][Python-url]
* [![JavaScript][JavaScript-badge]][JavaScript-url]
* [![HTML5][HTML5-badge]][HTML5-url]
* [![CSS3][CSS3-badge]][CSS3-url]
* [![Chart.js][Chartjs-badge]][Chartjs-url]
* [![Vercel][Vercel-badge]][Vercel-url]
* [![pytest][Pytest-badge]][Pytest-url]

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

<!-- GETTING STARTED -->
## Per iniziare

Per eseguire la dashboard in locale con il backend Python e generare uno snapshot aggiornato, segui i passaggi sotto.

### Prerequisiti

- Python 3.11 o successivo con `pip`
- Node.js 20 o successivo (opzionale, serve solo per la verifica sintattica di `script.js`)

### Installazione

1. Clona il repository:
   ```sh
   git clone https://github.com/skfallin/gigimeteo.git
   cd gigimeteo
   ```
2. Installa le dipendenze Python:
   ```sh
   python3 -m pip install -r requirements.txt
   ```
3. Genera uno snapshot iniziale in `data/`:
   ```sh
   python3 update_data.py
   ```
4. Avvia il server locale:
   ```sh
   python3 backend_server.py
   ```
5. Apri nel browser:
   ```text
   http://127.0.0.1:8000
   ```

Comandi utili per verificare il progetto dopo una modifica:

```sh
python3 -m pytest
node --check script.js
python3 -m py_compile update_data.py backend_server.py meteopuzzo_backend.py meteopuzzo_storage.py meteopuzzo_runtime.py vercel_api_common.py
```

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

<!-- USAGE EXAMPLES -->
## Utilizzo

### Configurazione frontend

Il frontend legge le impostazioni da [`config.js`](config.js):

```js
window.METEOPUZZO_CONFIG = {
    apiBaseUrl: '',
    liveRefreshEnabled: true,
};
```

- `apiBaseUrl: ''`: usa il backend same-origin; su Vercel è la scelta consigliata.
- `apiBaseUrl: 'https://tuo-backend.example.com'`: punta a un backend esterno quando il frontend vive su un altro dominio.
- `liveRefreshEnabled: true`: abilita la connessione al backend live.
- `liveRefreshEnabled: false`: forza la lettura dai soli snapshot statici.

Su Vercel il frontend prova prima `GET /api/dashboard` e usa quello snapshot come sorgente principale; se l'API non è raggiungibile, ripiega sui file statici in `data/`. Il fallback aiuta durante il bootstrap iniziale, ma in produzione la sorgente corretta resta l'API collegata a Blob.

### Endpoint API

- `GET /api/dashboard`: restituisce lo snapshot corrente, lo stato del backend e il payload completo per il frontend.
- `GET /api/health`: restituisce lo stato del backend e i metadati dello snapshot.
- `GET /api/refresh-status`: alias di `/api/health`.
- `POST /api/refresh`: richiede nuovi dati alla sorgente e aggiorna lo snapshot.
- `GET /api/cron-refresh`: endpoint dedicato al cron di Vercel.

### Deploy su Vercel

Il deploy completo pubblica frontend statico, API Python same-origin, aggiornamento live manuale, cron ogni 15 minuti e persistenza su Vercel Blob.

1. Importa il repository su Vercel.
2. Crea uno store Blob dal pannello Storage e collegalo al progetto.
3. Controlla che Vercel abbia aggiunto `BLOB_READ_WRITE_TOKEN` alle variabili d'ambiente del progetto.
4. Avvia il deploy.
5. Verifica che `GET /api/dashboard` risponda correttamente.
6. Premi `Ricarica` dal frontend e verifica che l'aggiornamento vada a buon fine.

Variabili d'ambiente obbligatorie in produzione:

- `BLOB_READ_WRITE_TOKEN`: aggiunta di solito in automatico quando colleghi lo store Blob al progetto.

Variabili d'ambiente consigliate:

- `CRON_SECRET`: protegge l'endpoint `/api/cron-refresh`; se impostata, il cron richiede l'header `Authorization: Bearer <CRON_SECRET>`.
- `METEOPUZZO_STORAGE=blob`: forza la modalità Blob anche se il token mancasse in ambienti particolari.
- `METEOPUZZO_BLOB_PREFIX=meteopuzzo/production`: controlla manualmente il namespace Blob.
- `METEOPUZZO_ALLOW_ORIGIN`: abilita CORS quando frontend e backend stanno su domini diversi.

Variabili opzionali per la configurazione meteo:

- `METEOPUZZO_STATION_SLUG`
- `METEOPUZZO_STATION_NAME`
- `METEOPUZZO_TIMEZONE`
- `METEOPUZZO_LOOKBACK_DAYS`
- `METEOPUZZO_MAX_STALE_MINUTES`
- `METEOPUZZO_EXPECTED_CADENCE_MINUTES`
- `METEOPUZZO_REQUEST_TIMEOUT_SECONDS`
- `METEOPUZZO_RETRIES`
- `METEOPUZZO_RETRY_DELAY_SECONDS`
- `METEOPUZZO_TRIGGER_ARCHIVE_REFRESH`

Il cron è già definito in [`vercel.json`](vercel.json):

```json
{
  "path": "/api/cron-refresh",
  "schedule": "*/15 * * * *"
}
```

In produzione Vercel invoca l'endpoint ogni 15 minuti, esegue la pipeline e salva lo snapshot su Blob, così il frontend trova sempre i dati più recenti.

### GitHub Pages e note operative

GitHub Pages resta utilizzabile solo come variante statica (tramite il workflow in [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml)) oppure come frontend separato collegato a un backend esterno, impostando `apiBaseUrl` in `config.js` e `METEOPUZZO_ALLOW_ORIGIN` sul backend. Per avere tutto sullo stesso hosting con aggiornamento live, Vercel resta la scelta consigliata.

Altre note utili in esercizio:

- [`Update Data.py`](Update%20Data.py) rimane come wrapper compatibile, ma l'entrypoint di riferimento è [`update_data.py`](update_data.py).
- [`backend_server.py`](backend_server.py) resta disponibile per sviluppo e debug locale anche con il progetto pubblicato su Vercel.
- Il lock di refresh evita doppio clic e richieste concorrenti nello stesso processo; su Vercel l'esecuzione è serverless, quindi la protezione è best-effort per singola istanza.
- Se MeteoProject non pubblica un dato più recente, l'aggiornamento si completa con snapshot rigenerato e `sourceUpdatedAt` invariato.

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

<!-- ROADMAP -->
## Piano di sviluppo

- [x] Pipeline Python per raccolta, validazione e generazione degli snapshot da MeteoProject
- [x] Dashboard web statica con schede riepilogative e grafici interattivi Chart.js
- [x] Server locale con aggiornamento live tramite `POST /api/refresh`
- [x] Deploy serverless su Vercel con persistenza su Vercel Blob e cron ogni 15 minuti

Consulta le [issue aperte](https://github.com/skfallin/gigimeteo/issues) per l'elenco completo delle proposte e dei problemi noti.

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

<!-- CONTRIBUTING -->
## Contribuire

Se vuoi proporre miglioramenti o correzioni, apri una issue con l'etichetta `enhancement` oppure invia una pull request seguendo questi passaggi:

1. Fai il fork del progetto.
2. Crea un branch per la tua modifica (`git checkout -b feature/nuova-funzione`).
3. Esegui il commit delle modifiche (`git commit -m 'Aggiunge nuova funzione'`).
4. Fai il push del branch (`git push origin feature/nuova-funzione`).
5. Apri una pull request.

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

### Principali contributori

<a href="https://github.com/skfallin/gigimeteo/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/gigimeteo" alt="Contributori del progetto" />
</a>

<!-- LICENSE -->
## Licenza

In questo repository non è ancora presente un file di licenza.

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

<!-- CONTACT -->
## Contatti

- GitHub: [skfallin](https://github.com/skfallin)
- Sito personale: [torinz.it](https://torinz.it)
- Repository del progetto: [https://github.com/skfallin/gigimeteo](https://github.com/skfallin/gigimeteo)

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Ringraziamenti

* [MeteoProject](https://www.meteoproject.it/) per i dati della stazione meteorologica di Montenero
* [Chart.js](https://www.chartjs.org/) per i grafici interattivi del frontend
* [Vercel](https://vercel.com/) per l'hosting delle funzioni Python serverless e Vercel Blob
* [Google Fonts](https://fonts.google.com/) per i font Manrope e IBM Plex Mono
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) per la struttura del README

<p align="right">(<a href="#readme-top">torna in cima</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/skfallin/gigimeteo.svg?style=for-the-badge
[contributors-url]: https://github.com/skfallin/gigimeteo/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/skfallin/gigimeteo.svg?style=for-the-badge
[forks-url]: https://github.com/skfallin/gigimeteo/network/members
[stars-shield]: https://img.shields.io/github/stars/skfallin/gigimeteo.svg?style=for-the-badge
[stars-url]: https://github.com/skfallin/gigimeteo/stargazers
[issues-shield]: https://img.shields.io/github/issues/skfallin/gigimeteo.svg?style=for-the-badge
[issues-url]: https://github.com/skfallin/gigimeteo/issues
[product-screenshot]: images/screenshot.png
[Python-badge]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
[JavaScript-badge]: https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[JavaScript-url]: https://developer.mozilla.org/docs/Web/JavaScript
[HTML5-badge]: https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white
[HTML5-url]: https://developer.mozilla.org/docs/Web/HTML
[CSS3-badge]: https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white
[CSS3-url]: https://developer.mozilla.org/docs/Web/CSS
[Chartjs-badge]: https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white
[Chartjs-url]: https://www.chartjs.org/
[Vercel-badge]: https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white
[Vercel-url]: https://vercel.com/
[Pytest-badge]: https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white
[Pytest-url]: https://docs.pytest.org/
