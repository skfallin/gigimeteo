<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h3 align="center">Stazione Meteo Montenero</h3>

  <p align="center">
    Weather dashboard for the Montenero station with a static frontend, Python pipeline, and on-demand live refresh, ready to run both locally and on Vercel.
    <br />
    <a href="#about-the-project"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/skfallin/gigimeteo/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/skfallin/gigimeteo/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#operating-modes">Operating Modes</a></li>
        <li><a href="#architecture">Architecture</a></li>
        <li><a href="#how-ricarica-refresh-works">How Ricarica (Refresh) Works</a></li>
        <li><a href="#storage">Storage</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#frontend-configuration">Frontend Configuration</a></li>
        <li><a href="#api-endpoints">API Endpoints</a></li>
        <li><a href="#deploying-on-vercel">Deploying on Vercel</a></li>
        <li><a href="#github-pages-and-operational-notes">GitHub Pages and Operational Notes</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![Screenshot of Stazione Meteo Montenero][product-screenshot]](https://github.com/skfallin/gigimeteo)

Stazione Meteo Montenero collects weather readings from MeteoProject and presents them in a static web dashboard with current values (temperature, wind, direction, humidity, pressure, rainfall) and interactive charts across multiple time ranges. The project runs locally through a built-in Python server, or on Vercel with Python serverless functions and persistent storage on Vercel Blob.

### Operating Modes

The project supports two runtime setups:

1. Local mode: the frontend is served by [`backend_server.py`](backend_server.py), snapshots are read from and written to `data/`, and the `Ricarica` (Refresh) button calls `POST /api/refresh`.
2. Vercel mode: the static frontend is published on the Vercel deployment, the Python APIs run under `api/`, and snapshots persist on Vercel Blob instead of the deployment filesystem. When clicking `Ricarica` (Refresh), the backend fetches new data from the source and the result remains available after page reloads and across subsequent invocations.

### Architecture

- [`update_data.py`](update_data.py): downloads the CSV from MeteoProject, attempts to trigger an archive refresh, validates the payload, and generates `latest.csv`, `series.json`, and `status.json`.
- [`meteopuzzo_backend.py`](meteopuzzo_backend.py): handles live refresh, local locking, operation status, and the shared API payload.
- [`meteopuzzo_storage.py`](meteopuzzo_storage.py): storage abstraction using `data/` locally and Vercel Blob in production.
- [`meteopuzzo_runtime.py`](meteopuzzo_runtime.py): selects the appropriate backend for the local environment or the Vercel runtime.
- [`backend_server.py`](backend_server.py): local HTTP server for development and debugging.
- [`api/dashboard.py`](api/dashboard.py), [`api/refresh.py`](api/refresh.py), [`api/health.py`](api/health.py), [`api/refresh_status.py`](api/refresh_status.py), [`api/cron_refresh.py`](api/cron_refresh.py): Python serverless functions used by Vercel.
- [`script.js`](script.js): dashboard frontend; queries `GET /api/dashboard` when a live backend is available and falls back to `data/*.json` if the backend does not respond.
- [`vercel.json`](vercel.json): Vercel configuration with maximum function duration, endpoint rewrites, security headers, and a 15-minute cron schedule.

### How Ricarica (Refresh) Works

When the user clicks `Ricarica` (Refresh), the flow follows seven steps:

1. The frontend sends `POST /api/refresh`.
2. The backend contacts MeteoProject and downloads the latest CSV.
3. The pipeline regenerates `latest.csv`, `series.json`, and `status.json`.
4. Locally, the files are saved in `data/`.
5. On Vercel, the same artifacts are published to Vercel Blob.
6. The frontend fetches `GET /api/dashboard` again.
7. The interface displays progress, outcome, and status as "nuovo dato" (new data), "fonte invariata" (source unchanged), or "errore" (error).

### Storage

Locally, storage uses the filesystem in the `data/` directory. On Vercel, snapshots are saved to Vercel Blob instead, because Vercel Functions have an ephemeral filesystem that is not shared across invocations. The default Blob prefix is `meteopuzzo/<VERCEL_ENV>` and can be overridden with `METEOPUZZO_BLOB_PREFIX`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![Python][Python-badge]][Python-url]
* [![JavaScript][JavaScript-badge]][JavaScript-url]
* [![HTML5][HTML5-badge]][HTML5-url]
* [![CSS3][CSS3-badge]][CSS3-url]
* [![Chart.js][Chartjs-badge]][Chartjs-url]
* [![Vercel][Vercel-badge]][Vercel-url]
* [![pytest][Pytest-badge]][Pytest-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

To run the dashboard locally with the Python backend and generate an updated snapshot, follow the steps below.

### Prerequisites

- Python 3.11 or higher with `pip`
- Node.js 20 or higher (optional, only needed for syntax checking `script.js`)

### Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/skfallin/gigimeteo.git
   cd gigimeteo
   ```
2. Install the Python dependencies:
   ```sh
   python3 -m pip install -r requirements.txt
   ```
3. Generate an initial snapshot in `data/`:
   ```sh
   python3 update_data.py
   ```
4. Start the local server:
   ```sh
   python3 backend_server.py
   ```
5. Open in your browser:
   ```text
   http://127.0.0.1:8000
   ```

Useful commands to verify the project after making changes:

```sh
python3 -m pytest
node --check script.js
python3 -m py_compile update_data.py backend_server.py meteopuzzo_backend.py meteopuzzo_storage.py meteopuzzo_runtime.py vercel_api_common.py
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

### Frontend Configuration

The frontend reads its settings from [`config.js`](config.js):

```js
window.METEOPUZZO_CONFIG = {
    apiBaseUrl: '',
    liveRefreshEnabled: true,
};
```

- `apiBaseUrl: ''`: uses the same-origin backend; recommended on Vercel.
- `apiBaseUrl: 'https://your-backend.example.com'`: points to an external backend when the frontend is hosted on a different domain.
- `liveRefreshEnabled: true`: enables connecting to the live backend.
- `liveRefreshEnabled: false`: forces reading from static snapshots only.

On Vercel, the frontend tries `GET /api/dashboard` first and uses that snapshot as the primary source; if the API is unreachable, it falls back to the static files in `data/`. The fallback helps during initial bootstrap, while in production the Blob-backed API remains the authoritative source.

### API Endpoints

- `GET /api/dashboard`: returns the current snapshot, backend status, and full payload for the frontend.
- `GET /api/health`: returns backend status and snapshot metadata.
- `GET /api/refresh-status`: alias for `/api/health`.
- `POST /api/refresh`: requests new data from the source and updates the snapshot.
- `GET /api/cron-refresh`: dedicated endpoint for the Vercel cron job.

### Deploying on Vercel

A full deployment publishes the static frontend, same-origin Python APIs, manual live refresh, a 15-minute cron job, and persistence on Vercel Blob.

1. Import the repository into Vercel.
2. Create a Blob store from the Storage panel and link it to the project.
3. Check that Vercel added `BLOB_READ_WRITE_TOKEN` to the project's environment variables.
4. Trigger the deployment.
5. Verify that `GET /api/dashboard` responds properly.
6. Click `Ricarica` (Refresh) in the frontend and verify that the update succeeds.

Required environment variables in production:

- `BLOB_READ_WRITE_TOKEN`: usually added automatically when you link the Blob store to the project.

Recommended environment variables:

- `CRON_SECRET`: protects the `/api/cron-refresh` endpoint; when set, the cron job requires the `Authorization: Bearer <CRON_SECRET>` header.
- `METEOPUZZO_STORAGE=blob`: forces Blob mode even if the token is missing in specific environments.
- `METEOPUZZO_BLOB_PREFIX=meteopuzzo/production`: manually controls the Blob namespace.
- `METEOPUZZO_ALLOW_ORIGIN`: enables CORS when frontend and backend live on different domains.

Optional variables for weather configuration:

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

The cron job is already defined in [`vercel.json`](vercel.json):

```json
{
  "path": "/api/cron-refresh",
  "schedule": "*/15 * * * *"
}
```

In production, Vercel invokes the endpoint every 15 minutes, runs the pipeline, and saves the snapshot to Blob so the frontend always finds up-to-date data.

### GitHub Pages and Operational Notes

GitHub Pages can still be used either as a static-only variant (via the workflow in [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml)) or as a separate frontend connected to an external backend by setting `apiBaseUrl` in `config.js` and `METEOPUZZO_ALLOW_ORIGIN` on the backend. To keep everything on the same host with live refresh, Vercel remains the recommended choice.

Additional operational notes:

- [`Update Data.py`](Update%20Data.py) remains as a compatibility wrapper, but the reference entrypoint is [`update_data.py`](update_data.py).
- [`backend_server.py`](backend_server.py) remains available for local development and debugging even when the project is deployed on Vercel.
- The refresh lock prevents double clicks and concurrent requests within the same process; on Vercel execution is serverless, so protection is best-effort per single instance.
- If MeteoProject has not published newer data, the refresh still completes with a regenerated snapshot and an unchanged `sourceUpdatedAt`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Python pipeline for fetching, validating, and generating snapshots from MeteoProject
- [x] Static web dashboard with summary cards and interactive Chart.js graphs
- [x] Local server with live refresh via `POST /api/refresh`
- [x] Serverless deployment on Vercel with Vercel Blob persistence and a 15-minute cron job

See the [open issues](https://github.com/skfallin/gigimeteo/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

If you want to propose improvements or fixes, open an issue with the `enhancement` label or submit a pull request by following these steps:

1. Fork the project.
2. Create a branch for your change (`git checkout -b feature/new-feature`).
3. Commit your changes (`git commit -m 'Add new feature'`).
4. Push the branch (`git push origin feature/new-feature`).
5. Open a pull request.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors

<a href="https://github.com/skfallin/gigimeteo/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/gigimeteo" alt="Project Contributors" />
</a>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

- GitHub: [skfallin](https://github.com/skfallin)
- Personal website: [torinz.it](https://torinz.it)
- Project repository: [https://github.com/skfallin/gigimeteo](https://github.com/skfallin/gigimeteo)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [MeteoProject](https://www.meteoproject.it/) for the Montenero weather station data
* [Chart.js](https://www.chartjs.org/) for the interactive frontend charts
* [Vercel](https://vercel.com/) for hosting the Python serverless functions and Vercel Blob
* [Google Fonts](https://fonts.google.com/) for the Manrope and IBM Plex Mono fonts
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) for the README structure

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/skfallin/gigimeteo.svg?style=for-the-badge
[contributors-url]: https://github.com/skfallin/gigimeteo/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/skfallin/gigimeteo.svg?style=for-the-badge
[forks-url]: https://github.com/skfallin/gigimeteo/network/members
[stars-shield]: https://img.shields.io/github/stars/skfallin/gigimeteo.svg?style=for-the-badge
[stars-url]: https://github.com/skfallin/gigimeteo/stargazers
[issues-shield]: https://img.shields.io/github/issues/skfallin/gigimeteo.svg?style=for-the-badge
[issues-url]: https://github.com/skfallin/gigimeteo/issues
[license-shield]: https://img.shields.io/github/license/skfallin/gigimeteo.svg?style=for-the-badge
[license-url]: https://github.com/skfallin/gigimeteo/blob/main/LICENSE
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
