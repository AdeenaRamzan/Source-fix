# Self-host SourceFix with Docker Compose

This deployment runs one SourceFix instance per customer environment. The
Next.js frontend is published on port 3000 and proxies API requests to the
private FastAPI service. SQLite data is stored in the `sourcefix-data` Docker
volume. No supplier approval, supplier communication, RFQ, or purchase-order
workflow is added.

## Requirements

- Docker Engine with the Docker Compose plugin
- A Groq API key for LLM-powered agent runs (baseline and supplier admin work
  without a key)

## Start

From the repository root, copy `.env.example` to `.env`, add the Groq key if
you want to run the agent, then build and start both services:

```sh
cp .env.example .env
docker compose up --build -d
```

In PowerShell, copy the file with:

```powershell
Copy-Item .env.example .env
```

Open [http://localhost:3000](http://localhost:3000). To use another host port,
set `SOURCEFIX_PORT` in `.env` before starting the services. The backend is
kept on the private Compose network; the frontend's server-side routes proxy
requests to it.

Check service health and logs with:

```sh
docker compose ps
docker compose logs -f
```

The backend health check waits for its API to respond, and the frontend waits
for a healthy backend before starting. The frontend also exposes
`GET /api/health`.

## Configuration and secrets

Only the backend receives `GROQ_API_KEY`; it is supplied at container runtime
from `.env` and is not copied into either image. Do not commit `.env` or put
the key in a Dockerfile, Compose file, or build argument. Leave the key blank
to use the baseline and supplier-management features without LLM agent runs.

The Compose setup sets `SOURCEFIX_DB_PATH=/data/suppliers.db`. On first use,
the named volume is initialized from the bundled demo database. Later runs
reuse that volume, so supplier edits survive container rebuilds and restarts.
Changing or rebuilding the image does not replace an existing volume.

## Back up and restore SQLite data

Create a consistent SQLite backup while the backend is running, then copy it
to the host:

```sh
docker compose exec -T backend python -c "import sqlite3; source=sqlite3.connect('/data/suppliers.db'); target=sqlite3.connect('/tmp/sourcefix-backup.db'); source.backup(target); target.close(); source.close()"
docker compose cp backend:/tmp/sourcefix-backup.db ./sourcefix-backup.db
```

To restore a backup, stop the backend before replacing the persisted file:

```sh
docker compose stop backend
docker compose cp ./sourcefix-backup.db backend:/data/suppliers.db
docker compose run --rm --no-deps --user 0:0 backend chown sourcefix:sourcefix /data/suppliers.db
docker compose start backend
```

Keep a separate copy of the backup before restoring. The Docker volume remains
the authoritative live database; deleting it removes supplier changes.

## Stop and upgrade

Stop the containers without deleting supplier data:

```sh
docker compose down
```

After pulling an application update, rebuild and start the services:

```sh
docker compose up --build -d
```

Do not use `docker compose down -v` unless you intend to delete the persisted
SQLite volume and all supplier changes.

## Verification

Run the Python backend tests from `backend/` and the TypeScript gatekeeper
tests from `frontend/` as described in the repository README. The image
health checks verify service availability; they do not replace those tests.
