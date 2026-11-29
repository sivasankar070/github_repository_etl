# GitHub Repository ETL Pipeline

A Python-based ETL pipeline that extracts repository information from the GitHub REST API, transforms it with Pandas, and loads it into PostgreSQL. The project can run directly from the command line or be orchestrated with Apache Airflow using Astro Runtime.

The same ETL modules are used in both execution modes. Airflow orchestrates the existing Python code rather than maintaining a separate copy of the extraction, transformation, and loading logic.

## Project overview

The pipeline retrieves repositories for a GitHub user or organization and processes repository details and topic relationships.

**Supported GitHub account types:**

- `users` — a GitHub user account
- `orgs` — a GitHub organization

The pipeline uses paginated GitHub API requests (`per_page=100`) and validates that at least one repository was returned. A non-existent account, API error, or account with no accessible repositories causes extraction to fail rather than passing an empty dataset to transformation.

## Architecture

```text
                         GitHub REST API
                                |
                                v
                    1. Extract (src/extract.py)
                                |
                                v
                       Raw JSON repository data
                                |
                                v
                  2. Transform (src/transform.py)
                                |
                    +-----------+-----------+
                    |                       |
                    v                       v
             Repositories data       Repository topics data
                    |                       |
                    +-----------+-----------+
                                |
                                v
                     3. Load (src/load.py)
                                |
                                v
                            PostgreSQL
```

### ETL stages

**1. Extract**

- Calls the GitHub REST API for a user or organization.
- Retrieves all available pages of repositories.
- Handles HTTP errors and request failures.
- Fails when no repositories are returned.
- Saves the raw response as JSON.

**2. Transform**

- Converts the extracted records into Pandas DataFrames.
- Selects the repository attributes required by the pipeline.
- Applies defaults to missing description and language values.
- Converts repository timestamps to UTC datetimes.
- Validates required numeric fields and repository IDs.
- Separates repository topic relationships into their own DataFrame.
- Checks topic values and duplicate repository-topic relationships.

**3. Load**

- Loads repository records into PostgreSQL using an upsert (`ON CONFLICT ... DO UPDATE`).
- Replaces the topic relationships for the repositories included in the current extraction, avoiding stale topic associations.
- Uses a transaction controlled by the orchestration layer: commit on success and rollback on failure.

## Technology stack

| Component | Technology |
|---|---|
| Programming language | Python |
| API integration | GitHub REST API, Requests |
| Data transformation | Pandas |
| Database | PostgreSQL |
| Database driver | Psycopg 3 |
| Orchestration | Apache Airflow 3 |
| Airflow distribution | Astro Runtime |
| Containerization | Docker |
| Testing | Pytest, unittest.mock |

## Repository structure

```text
github_repository_etl/
|
|-- dags/
|   |-- github_repository_etl_dag.py  # Main Airflow DAG
|   |-- exampledag.py                 # Astro example DAG (optional)
|   `-- .airflowignore
|
|-- src/
|   |-- __init__.py
|   |-- extract.py                    # GitHub API extraction
|   |-- transform.py                  # Data cleaning and validation
|   |-- load.py                       # PostgreSQL loading logic
|   `-- main.py                       # Command-line ETL entry point
|
|-- tests/
|   |-- test_extract.py
|   |-- test_transform.py
|   |-- test_load.py
|   `-- test_main.py
|
|-- data/
|   `-- raw/                          # Local raw JSON output
|
|-- include/
|   `-- github_etl/runs/               # Run-specific Astro output
|
|-- sql/                              # SQL setup or database scripts
|-- notebooks/                        # Exploration and experiments
|-- plugins/                          # Airflow plugins, if required
|-- logs/                             # Local application logs
|
|-- .dockerignore
|-- .gitignore
|-- Dockerfile
|-- packages.txt
|-- requirements.txt
|-- airflow_settings.yaml
|-- README.md
`-- .env                              # Local environment variables (not committed)
```

Generated files such as local data, logs, Python caches, pytest caches, Astro metadata, and run-specific ETL outputs are excluded from Git through `.gitignore`. Keep credentials out of source control and out of the Docker image.

## Prerequisites

For local execution:

- Python 3.13 or a compatible Python version supported by the dependencies.
- PostgreSQL.
- A GitHub personal access token available as an environment variable.

For Airflow orchestration:

- Docker Desktop with its WSL 2 backend enabled on Windows.
- Astro CLI.
- An Astro project environment that can reach the PostgreSQL server.

## Configuration

Create a local `.env` file in the project root. Do not commit this file.

```env
GITHUB_TOKEN=your_github_token

DB_HOST=localhost
DB_PORT=5432
DB_NAME=github_repository
DB_USER=your_postgres_username
DB_PASSWORD=your_postgres_password
```

The application loads these settings from environment variables. `GITHUB_TOKEN` is used for GitHub API requests. The database variables are used by the PostgreSQL connection code.

For local command-line execution, `DB_HOST` will normally be `localhost` when PostgreSQL runs on the same machine.

For the Astro DAG running inside Docker while PostgreSQL runs on the Windows host, the DAG uses `host.docker.internal` as the database host override. If PostgreSQL runs somewhere else, adjust the connection configuration in `dags/github_repository_etl_dag.py` to match that environment.

Do not place real tokens or passwords in `Dockerfile`, `requirements.txt`, DAG source code, or a committed example environment file. Configure secrets through the environment or your deployment's secrets mechanism.

## Database setup

Create the PostgreSQL database configured by `DB_NAME` (the example value is `github_repository`). Create the target tables expected by `src/load.py` before running the pipeline:

- `repositories` — repository-level attributes.
- `repository_topics` — repository-to-topic relationships.

The loading code expects the table definitions and conflict keys used in `src/load.py`. Review that module and the SQL files in `sql/` when preparing a new database. The ETL loader does not create the database or target tables automatically.

## Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd github_repository_etl
```

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Install the test dependency if it is not already available:

```bash
pip install pytest
```

### 4. Configure the environment

Create the `.env` file using the variables shown in the [Configuration](#configuration) section, and ensure PostgreSQL and the required target tables are ready.

## Run the ETL locally

Run from the project root so Python resolves `src` as a package.

**Interactive mode:**

```bash
python -m src.main
```

The program prompts for the GitHub account owner and account type.

**Pass arguments directly:**

For a user account:

```bash
python -m src.main --owner sivasankar070 --account-type users
```

For an organization:

```bash
python -m src.main --owner <organization_name> --account-type orgs
```

The local execution path writes the raw JSON to `data/raw/repositories.json` by default and writes application logs under `logs/`.

## Run with Apache Airflow and Astro

The Airflow DAG is defined in `dags/github_repository_etl_dag.py` and uses the functions in `src/`. It runs three tasks:

```text
extract  ->  transform  ->  load
```

The DAG is configured for manual triggering (`schedule=None`). When triggering it from the Airflow UI, provide these parameters:

| Parameter | Description | Example |
|---|---|---|
| `owner` | GitHub username or organization name | `sivasankar070` |
| `account_type` | GitHub account endpoint type | `users` or `orgs` |

### Start the Astro environment

From the project root:

```bash
astro dev start
```

On environments where the local proxy causes connection issues, use:

```bash
astro dev start --no-proxy
```

Astro prints the local Airflow UI address when the environment starts. Open that address, locate the `github_repository_etl` DAG, and trigger it with the required parameters.

Useful development commands:

```bash
astro dev parse       # Check DAG parsing
astro dev restart     # Rebuild and restart after Dockerfile or copied source changes
astro dev stop        # Stop the local Astro environment
```

The `Dockerfile` copies the shared `src/` package into the Astro Runtime image. After changing files that are copied into the image, restart/rebuild the Astro environment before triggering a new run so the worker uses the updated code.

### Airflow run output

Each DAG run uses its own output directory under:

```text
include/github_etl/runs/<run_id>/
```

The extraction task writes the raw JSON there. The transformation task writes its processed repository and topic datasets under that run's `processed/` directory. This keeps different DAG runs' intermediate files separate. These generated run directories are excluded from Git.

## Run tests

Run the test suite from the project root:

```bash
python -m pytest -v
```

The tests cover the ETL modules, including transformation validation, mocked API extraction behaviour, database loading behaviour, and transaction handling in the main orchestration function. The unit tests use mocks so they do not require live GitHub API calls or database writes.

## Logging and error handling

- Each ETL stage logs its progress and failures.
- Exceptions are logged with their traceback and re-raised so the caller or Airflow can mark the task as failed.
- The command-line entry point manages the database transaction and closes the connection.
- The Airflow load task commits after both datasets load successfully and rolls back if loading fails.
- The Airflow DAG is configured with retries for task failures.

For a failed Airflow task, open the task instance in the Airflow UI and inspect its log. The log identifies the task and stage where the error occurred.

## Design considerations

- **One ETL codebase:** local execution and Airflow orchestration call the same functions in `src/`.
- **Paginated extraction:** all repository pages are collected instead of relying on the first API response page.
- **Run-specific intermediate data:** Airflow tasks exchange file paths and use a separate folder for each DAG run.
- **Repository upsert:** rerunning the pipeline updates existing repository records instead of creating duplicates.
- **Topic relationship replacement:** topic links are refreshed for repositories in the current extraction, including repositories whose current topic list is empty.
- **Transactional loading:** repository and topic changes are committed together or rolled back on failure.
- **Validation before transformation:** an empty extraction is rejected in the extraction stage.

## Troubleshooting

| Problem | What to check |
|---|---|
| GitHub returns `404` | Confirm the owner exists and that `account_type` is correct (`users` or `orgs`). |
| No repositories found | Confirm the account has repositories accessible to the token. The extraction stage intentionally rejects an empty result. |
| Missing GitHub token | Check that `GITHUB_TOKEN` is available to the process running the ETL. |
| PostgreSQL connection error locally | Check PostgreSQL is running and that `DB_HOST`, `DB_PORT`, credentials, and database name are correct. |
| PostgreSQL connection error in Astro | Check container-to-host networking. When PostgreSQL runs on the Windows host, the DAG uses `host.docker.internal`. |
| Raw JSON file cannot be created | Check that the selected output path is the one passed to `extract_repositories()` and that its parent directory is created before writing. |
| DAG changes do not appear in Astro | Check DAG parsing and restart the Astro environment after changes to code copied into the image. |

## Future improvements

Potential extensions include scheduling regular ingestion, adding incremental extraction based on repository update timestamps, adding data-quality checks against the database, and publishing pipeline metrics or a dashboard.
