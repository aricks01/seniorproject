# StegApp — Tools Used

StegApp is a small web toolkit for steganography operations on image/audio
files. The frontend is static HTML/CSS/JS; the backend is a Python API that
shells out to two Linux command-line steganography tools. Below is every tool in
the project and how it's used.

## Steganography engines (the core external tools)

| Tool | Where | Used for |
|------|-------|----------|
| **steghide** | installed via apt in the Docker image | Embed and Extract |
| **stegseek** | prebuilt `.deb` from GitHub releases | Detect and Crack |

- **steghide** does the actual hide/recover work. [backend/stego.py](backend/stego.py)
  wraps `steghide embed` (Embed page) and `steghide extract` (Extract page). The
  passphrase is always passed with `-p` so steghide never stops at an
  interactive prompt.
- **stegseek** is steghide's fast cracker. It's used two ways:
  - **Detect** runs `stegseek --seed`, which recovers the per-file seed steghide
    leaves behind. A found seed strongly implies something was embedded, without
    recovering the passphrase.
  - **Crack** runs stegseek against a wordlist to recover an unknown passphrase
    and extract the payload.
- The README's intro mentions `stegdetect` as an example, but the code only
  calls steghide and stegseek.

Both binaries are checked with `--version` during the Docker build, so a broken
install fails the build instead of the first request.
[backend/config.py](backend/config.py) lets their paths be overridden with
`STEGHIDE_BIN` / `STEGSEEK_BIN`.

## Backend framework and runtime

| Tool | Role |
|------|------|
| **Python 3.11+** | backend language |
| **FastAPI** | web framework / API routes, in [backend/app.py](backend/app.py) |
| **Starlette** | ASGI toolkit under FastAPI; serves the frontend via `StaticFiles` |
| **Pydantic** | request/response models (FastAPI dependency) |
| **Uvicorn** | ASGI server that runs the app |
| **python-multipart** | parses the multipart file uploads |

FastAPI serves both the API (`/api/*`) and the static frontend from the same
origin, so there are no CORS issues in local use. CORS middleware is included
anyway for the case where the frontend is hosted separately (e.g. Render) and
the backend runs on Kali.

**Concurrency / jobs:** the long-running operations (detect, crack) use Python's
standard **`threading`** and **`subprocess`** — no Celery or Redis.
[backend/jobs.py](backend/jobs.py) runs each job in a daemon thread and keeps
jobs in an in-memory dict; [backend/stego.py](backend/stego.py) launches each
tool with `subprocess.Popen`, streams stegseek's `Progress: NN%` lines for the
live progress bar, and stores the live process handle so a job can be cancelled.

## Frontend

| Tool | Role |
|------|------|
| **Plain HTML/CSS/JS** | no framework or build step — the pages are `*.html` + [common.js](common.js) + [style.css](style.css) |
| **Google Fonts** | `Space Grotesk` + `JetBrains Mono`, loaded via CDN in [style.css](style.css) |
| **Browser APIs** | `fetch` for API calls, `localStorage` for the API key / backend URL |

[common.js](common.js) is shared across all pages: it submits the forms, polls
`/api/jobs/{id}`, updates the progress bar, and handles file downloads.

## Mock backend (for development)

- **`mock_api.py`** — a stdlib-only fake backend built on Python's `http.server`.
  It serves the UI and fakes every `/api/*` route with canned results and a
  progress ramp, so the whole UI can be exercised on Windows without
  steghide/stegseek installed.

## Packaging and deployment

| Tool | Role |
|------|------|
| **Docker** | single-stage image ([docker/Dockerfile](docker/Dockerfile)) bundling the app plus steghide/stegseek on a `python:3.11-slim-bookworm` base |
| **Docker Compose** | [docker/docker-compose.yml](docker/docker-compose.yml) — one `stegapp` service, port 8080, a data volume, and a read-only mount of the host's `/usr/share/wordlists` |
| **Render** | hosting target for the frontend (per `requirements.txt` and `run-kali.sh`); the plain Python runtime can't install steghide/stegseek, so those ops need the Docker image |
| **cloudflared** | [run-kali.sh](run-kali.sh) opens a Cloudflare quick tunnel to expose a local Kali backend to the Render-hosted frontend |
| **git / GitHub** | source control (`github.com/aricks01/seniorproject`) |

## Supporting tools and inputs

- **Wordlists** — a bundled `backend/wordlists/sample.txt`, plus Kali's
  `/usr/share/wordlists` (e.g. rockyou) when present. Used by the Crack
  operation.
- **Standard-library helpers** in the backend: `subprocess`, `threading`,
  `tempfile`, `shutil`, `pathlib`, `re`, `uuid`.
