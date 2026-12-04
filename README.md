---
subtitle:   Poll application
author:     Victor TRENCIC
version:    0.2.0
---

A small web poll application: users vote on one page and watch the results update live on another. It is made of three services, backed by Redis and PostgreSQL.

## Architecture

```
poll --(RPUSH votes)--> Redis --(BLPOP votes)--> worker --(UPSERT)--> PostgreSQL <--(SELECT)-- result
```

Each service is described in its own README: [poll](poll/README.md), [worker](worker/README.md), [result](result/README.md).

`schema.sql`, at the root of this directory, must be applied to the PostgreSQL database before the worker or the result service can do anything useful: it creates the `votes` table they both depend on.

## Environment variables

### poll

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `OPTION_A` | no | `Ansible` |
| `OPTION_B` | no | `Chef` |
| `OPTION_C` | no | `Puppet` |
| `OPTION_D` | no | `SaltStack` |

### worker

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

### result

| Env var | Required | Default |
|---|---|---|
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

## Backing services

This application expects:

- **Redis 8.x**, listening on port 6379. It may be protected with a password (`requirepass`); if so, set `REDIS_PASSWORD` above.
- **PostgreSQL 18**, with `schema.sql` applied to the target database beforehand.

## My part

---
author: Robin Milanini
---

The project requires Docker and Docker Compose.
What has been done:

- Created Dockerfiles to build the poll, result, and worker containers
- The Dockerfiles were designed based on the requirements specified in the README.md files for each of the poll, result, and worker folders
- Created a Compose file that, in addition to building the containers, includes the Redis queue and the PostgreSQL database
- `poll` and `result` are the only containers that expose ports, as they are the only ones visible on the front end.
- The backend, on the other hand, does not expose any ports (worker, Redis, and PostgreSQL) because this helps secure the backend, which is responsible for running all the containers.
- To avoid exposing the secret, the password variable has been placed in an .env file to automate the process and added to .gitignore to prevent it from being leaked when the project is pushed.
- Added a named Docker volume for the PostgreSQL data directory, so the votes survive `docker compose down` and container recreation (only `docker compose down -v` deletes them).
- Added `restart: always` policies to the worker and result services, so they recover automatically if PostgreSQL is temporarily unavailable (the worker exits on a failed database write, and result loses its connection mid-run), and come back after a host reboot.
- Redis now requires a password (`requirepass`), set through the `REDIS_PASSWORD` variable, so poll and worker authenticate to the queue automatically.
- All environment variables are centralized in the .env file (see How to run), so recreating the containers requires no manual configuration.
- Added a BuildKit cache mount for the Maven dependencies in the worker Dockerfile, so changing a dependency version in `pom.xml` does not re-download the whole dependency cache.

## How to run

Create the .env file at the root of the project, next to compose.yaml, and fill in the following variables (a ready-to-copy template is provided in `.env.example`):

```
POSTGRES_PASSWORD=my-password
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=db
POSTGRES_USER=user

REDIS_HOST=redis
REDIS_PASSWORD=my-redis-password
```

Docker Compose requires the .env file.
To launch it, simply run this command: docker compose up --build
Once the command has been run, just open a browser and enter http://localhost:8080 and http://localhost:8081 to launch the poll (8080) and the results page (8081).
Once a vote has been cast in the poll, the results page displays the vote in real time.

Note: `docker compose down` keeps the vote history (it is stored in a named volume), but `docker compose down -v` deletes the volume and all votes with it.
