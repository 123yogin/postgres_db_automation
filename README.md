# PostgreSQL Database Automation

Automated PostgreSQL audit and evidence-collection pipeline that exports query results to CSV, captures timestamped terminal screenshots inside a virtual X11 display, and optionally syncs output artifacts to Google Drive via `rclone`.

## Features

- **Automated CSV exports** — Connects via `psql` (`COPY ... TO STDOUT WITH CSV HEADER`) to export query results as timestamped CSV files (`<folder>_RDS_<timestamp>.csv`) inside database-specific folders under `OUTPUT_DIR`.
- **Headless terminal screenshot capture** — Launches an isolated `Xvfb` virtual display (`:99`, `7680x4320`) with `xfwm4` and `xfce4-terminal`, driven automatically with `xdotool`.
- **Paginated query verification** — Queries row counts via `psycopg2`, configures aligned `psql` table formatting with borders and disabled paging, and captures paginated result sets (`LIMIT`/`OFFSET`) bracketed by `\! date` timestamps.
- **Dual screenshot capture with fallback** — Captures full-screen PNG evidence per page using `scrot`, falling back to ImageMagick `import` if needed.
- **SOX-structured Google Drive sync** — When `RCLONE_CONFIG_DATA` is provided, normalizes the `rclone` configuration into a temporary file, syncs generated artifacts to a quarterly `Devops/Security/SOX/SOX-<year>-Q<quarter>/Commerce-Postgres/<timestamp>` path, and removes the temporary config afterward.
- **Pre-run cleanup and signal handling** — Clears previous files in `OUTPUT_DIR` at startup and terminates background `Xvfb`, XFCE, and `psql` processes on exit or `SIGINT`.
- **Containerized and WSL-ready** — Includes both a `Dockerfile` (`ubuntu:22.04`) with all system dependencies preinstalled and a `wsl_setup.sh` bootstrap script for WSL Ubuntu environments.

## Tech Stack

- **Language & Python Packages**: Python 3, `psycopg2-binary`, `python-dotenv` (`requirements.txt`, `Dockerfile`)
- **Database Tooling**: `postgresql-client` (`psql`)
- **Virtual Display & UI Automation**: `Xvfb`, `xfce4`, `xfce4-terminal`, `xfwm4`, `xdotool`, `scrot` (`Dockerfile`, `wsl_setup.sh`)
- **Cloud Sync**: `rclone` (`Dockerfile`, `psql_wsl.py`)
- **Container & Host Environment**: Docker (`ubuntu:22.04`), Bash / WSL Ubuntu (`wsl_setup.sh`)

## Architecture

```mermaid
flowchart LR
    ENV[Environment Variables] --> PY[psql_wsl.py]
    PY --> XVFB[Xvfb and xfwm4 Display]
    PY --> PG[(PostgreSQL Database)]
    PG -->|COPY TO STDOUT CSV| CSV[CSV Export in OUTPUT_DIR]
    PY -->|Launch and drive psql| TERM[xfce4-terminal via xdotool]
    TERM -->|Paginated query with date stamps| PG
    XVFB -->|Capture virtual screen| SCROT[scrot Screenshot]
    SCROT -->|Save PNG per page| PNG[PNG Screenshots in OUTPUT_DIR]
    CSV --> RCLONE[rclone Sync]
    PNG --> RCLONE
    RCLONE -->|Quarterly SOX folder| GDRIVE[(Google Drive)]
```

## Project Structure

```text
postgres_db_automation/
├── .dockerignore       # Build context exclusions for Docker
├── .env.example        # Environment variable template
├── .gitignore          # Git exclusions for .env, output/, and Python caches
├── Dockerfile          # Ubuntu 22.04 image with Xvfb, XFCE, psql, rclone, and Python deps
├── README.md           # Project documentation
├── psql_wsl.py         # Main automation script (CSV export, screenshots, rclone sync)
├── requirements.txt    # Python dependencies (psycopg2-binary, python-dotenv)
└── wsl_setup.sh        # WSL Ubuntu setup script for system packages and Python venv
```

## Run Locally

### Environment Variables

Copy `.env.example` to `.env` and populate the variables needed for your environment:

```bash
cp .env.example .env
```

| Variable | Description | Example Placeholder |
| --- | --- | --- |
| `LINECRICKET_HOST` | PostgreSQL host for the configured database | `your-db-host` |
| `LINECRICKET_DB_NAME` | Database name | `your-db-name` |
| `LINECRICKET_USER` | PostgreSQL username for the configured database | `your-db-user` |
| `LINECRICKET_PASSWORD` | PostgreSQL password for the configured database | `your-db-password` |
| `DROPTRACK_USER` | Optional username for the secondary database entry in `.env.example` | `your-db-user` |
| `DROPTRACK_PASSWORD` | Optional password for the secondary database entry in `.env.example` | `your-db-password` |
| `RCLONE_CONFIG_DATA` | Optional `rclone` Google Drive config values; if empty, upload is skipped | `your-rclone-config-here` |
| `OUTPUT_DIR` | Directory where CSV exports and PNG screenshots are written | `/app/output` |

### Option 1: Run with Docker

```bash
docker build -t postgres-automation .
docker run --rm --env-file .env postgres-automation
```

### Option 2: Run on WSL Ubuntu

1. Run the one-time environment setup script (installs XFCE, Xvfb, `scrot`, `xdotool`, `postgresql-client`, and creates `~/db_automation_venv`):

```bash
bash wsl_setup.sh
```

2. Activate the virtual environment, install the Python dependencies from `requirements.txt`, and run the automation script (ensure `rclone` is also installed if using `RCLONE_CONFIG_DATA`):

```bash
source ~/db_automation_venv/bin/activate
pip install -r requirements.txt
python3 psql_wsl.py
```
