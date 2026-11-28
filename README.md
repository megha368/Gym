# Flow Studio: Gym Class Booking

A web app for a gym/yoga studio. Members register, buy a pass, browse the weekly schedule,
book classes, join a waitlist when a class is full, and cancel for free. When someone cancels,
the first person on the waitlist is promoted automatically.

In Assignment 2 the Assignment 1 monolith was split into **two services**, each with its own
SQL Server database, plus a static UI, and deployed to Azure by a CI/CD pipeline.

**Live:** <https://mlalexstudents2026ui.z1.web.core.windows.net>
(after a quiet period the first load says "starting up" for up to a minute: everything
scales to zero)

| Part | What it owns | Code |
|---|---|---|
| **Scheduling** service | class types, instructors, sessions | `services/scheduling/` |
| **Bookings** service | members and login, passes, bookings, waitlist, audit log | `services/bookings/` |
| **UI** | static HTML/JS pages that call both services from the browser | `ui/` |

Bookings calls Scheduling over HTTP (`GET /sessions/{session_id}`) when it books a class or
lists a member's bookings. If Scheduling is down, booking answers 503 with a clear message and
the member's bookings are still listed without their details (see ADR-6). Each service's API
is described in its `openapi.yaml`, and the whole system in `system.yaml`.

Built with Python 3.12, Flask, SQL Server (pymssql), gunicorn, plain HTML/JS, pytest,
Docker and GitHub Actions.

## Running everything locally (docker compose)

Needs Docker Desktop (on Apple Silicon, turn on *Use Rosetta* in Docker's settings, because
SQL Server only has an Intel image).

```bash
git clone https://github.com/megha368/Gym.git
cd Gym
cp .env.example .env          # then choose your own passwords in .env (see the comments)
docker compose up --build
```

Open <http://localhost:8080>. Compose starts SQL Server, a one-off job that creates the two
databases and their logins (`db/init.sql`), both services and nginx serving the UI. On first
start each service applies its migrations, and Scheduling adds a week of demo classes.

| Address | What |
|---|---|
| <http://localhost:8080> | the UI |
| <http://localhost:8001/health>, <http://localhost:8001/sessions> | Scheduling |
| <http://localhost:8000/health> | Bookings |

To see partial failure: `docker compose stop scheduling`, then use the UI (My bookings still
works, booking says the schedule is unavailable); `docker compose start scheduling` to restore.
To start again with empty databases: `docker compose down -v` (deletes all local data).

## Running a single service

Each service is a normal Flask app with its own `requirements.txt`. It needs a SQL Server
database, for example the one from compose (`docker compose up -d db db-init`):

```bash
cd services/scheduling
python -m venv venv && source venv/bin/activate
pip install -r requirements-dev.txt
export DATABASE_URL="mssql://scheduling_user:<SCHEDULING_DB_PASSWORD from .env>@localhost:1433/scheduling"
python app.py                 # http://localhost:8001
```

For Bookings, use `services/bookings`, `bookings_user` and the `bookings` database, and also
set `SECRET_KEY` (any long string). It listens on 8000 and finds Scheduling at
`SCHEDULING_URL` (default `http://localhost:8001`). Every setting is an environment variable;
they are all listed, with defaults, in `system.yaml`.

## Tests and coverage

Unit tests run against a real SQL Server database (`<service>_test`, created and emptied by
the tests). With the compose database running:

```bash
cd services/scheduling
export TEST_DATABASE_URL="mssql://sa:<MSSQL_SA_PASSWORD from .env>@localhost:1433/scheduling_test"
ruff check .
pytest --cov=scheduling --cov-report=term-missing --cov-fail-under=70
```

and the same in `services/bookings` with `bookings_test` and `--cov=bookings`. In Bookings'
unit tests, Scheduling is replaced by a stub (`tests/scheduling_stub.py`); the integration
tests use the real services:

```bash
docker compose up -d --build
pip install -r tests/integration/requirements.txt
pytest tests/integration                                   # both services running
docker compose stop scheduling
EXPECT_SCHEDULING_DOWN=1 pytest tests/integration          # Scheduling stopped
```

`python tools/validate_system.py` (after `pip install -r tools/requirements.txt`) checks
`system.yaml` against `system.schema.json`, the OpenAPI documents, and both against the code.

## How deployment works

```
pull request ──► CI (ci.yml): validate docs · lint · unit tests ≥70% · build images · integration test
merge to main ─► CD (cd.yml): CI again ─► push images to GHCR, tagged with the commit SHA
                                        ─► update both Container Apps to those images
                                        ─► wait until both /health report that SHA
                                        ─► upload ui/ (with the services' URLs) to the storage website
```

- Nothing is deployed by hand: every change reaches Azure through a pull request merged into
  `main`. A failed test, lint, build, validation or health check stops the run.
- The pipeline signs in to Azure as the managed identity `mlal-exstudents2026-github` with
  OIDC, so no Azure password is stored. The database passwords and the token key are GitHub
  Actions secrets, passed to the Container Apps as secrets.
- Each service applies its new migrations when it starts. Migration 002 (`duration_minutes`
  on sessions) was deployed this way onto a database that already held data (see the report).

| Azure resource | Name |
|---|---|
| Resource group | `rg-mlal-exstudents2026` |
| UI (Storage static website) | `mlalexstudents2026ui` |
| Container Apps environment | `mlal-exstudents2026-env` |
| Container Apps (0 to 1 replica) | `mlal-exstudents2026-scheduling`, `mlal-exstudents2026-bookings` |
| SQL server (denmarkeast) | `mlal-exstudents2026-sql-denmarkeast` |
| Serverless databases | `mlal-exstudents2026-scheduling-db`, `mlal-exstudents2026-bookings-db` |
| Pipeline identity | `mlal-exstudents2026-github` |

**Reproducing the initial Azure setup:** follow [docs/azure-setup.md](docs/azure-setup.md)
step by step (subscription and region, resource group, storage website, SQL server, databases
and users, Container Apps, the pipeline's identity, GitHub secrets and variables, first deploy,
Reader access). The SQL server is named `<prefix>-sql-denmarkeast` instead of `<prefix>-sql`
because the other allowed regions refused new SQL servers; the guide explains this.

## Using the app

1. Click **Join** and create an account.
2. Open **My bookings** and add a pass (drop-in, class pack, or membership).
3. Go to **Schedule** and click **Book**. If a class is full, the button becomes
   **Join waitlist**.
4. Cancel from **My bookings**. Cancelling is free until the class starts and returns the
   pass credit, and the next waitlisted member with a valid pass gets the spot.

## Project structure

```
services/scheduling/      Scheduling service: app.py, scheduling/ (rules), migrations/, tests/, Dockerfile, openapi.yaml
services/bookings/        Bookings service: app.py, routes.py, bookings/ (rules), migrations/, tests/, Dockerfile, openapi.yaml
  bookings/strategies.py    Strategy pattern: how each pass type is validated and used
  bookings/events.py        Observer pattern: in-process event bus (waitlist promotion)
  bookings/commands.py      Command pattern: book/cancel commands that write the audit log
  bookings/scheduling_client.py   the only code that calls Scheduling (HTTP, with a timeout)
ui/                       static pages; config.js holds the services' URLs
db/init.sql               local only: creates the two databases and logins
tests/integration/        tests against the whole system in docker compose
tools/validate_system.py  checks system.yaml and the OpenAPI documents
deploy/                   the script the CD job uses to update a Container App
docs/azure-setup.md       the one-time Azure setup
.github/workflows/        ci.yml and cd.yml
system.yaml               machine-readable description of the system (schema: system.schema.json)
ADR.md, AI_USAGE.md       decision records and log of AI use
```

## Known limitations

- After a quiet period the first request waits up to about a minute for the container to start
  and the database to resume (scale to zero, see ADR-8).
- There is no admin screen: sessions come from the demo data, which tops itself up to a week ahead.
- A session cancelled in Scheduling is only shown as cancelled in My bookings; Bookings isn't
  notified and doesn't refund passes (see ADR-10).
- No password reset, email verification or notifications (see ADR-5).

## Security incidents

None so far. (If a credential is ever leaked: revoke or rotate it, remove it from the code, and
record here what leaked, when, and what was done.)

## AI disclosure

I used Claude (Anthropic) during this assignment, as logged entry by entry in
[AI_USAGE.md](AI_USAGE.md), with what I asked, what I changed, and an explanation in my own
words of every file it produced, including the Dockerfiles, compose file, workflows and deploy
script. I reviewed, ran and tested everything, and the design decisions and their reasons are
recorded in ADR.md.
