# Local Containers

This directory defines the local development stack for the IVOLVE application. Docker Compose starts the frontend, authentication API, roadmap API, and MySQL database on one private Docker network.

## Services

| Service | Purpose | Local access |
|---|---|---|
| `frontend` | Web UI, signup, login, and roadmap page | http://localhost:3000 |
| `auth-service` | Flask API for account registration and login | Internal port 5000 |
| `roadmap-service` | Spring Boot API serving roadmap content | Internal port 8080 |
| `mysql` | Persistent database for application accounts | Internal port 3306 |

The frontend is the only service published to the host. Backend traffic uses Compose service names. MySQL data is stored in the `mysql-data` named volume and survives container recreation.

## Start the stack

Run these commands from the repository root in PowerShell:

Command jobs, in order:

1. `Copy-Item` creates your local environment file from the safe example. Edit it and set local-only passwords/session secret.
2. `roadmap-builder` runs Maven in the Compose build profile and produces the Roadmap service JAR required by the local image.
3. `up --build --detach` builds images and starts the full stack in the background.
4. `ps` lists each service and its health/state so you can confirm startup.

```powershell
Copy-Item docker/.env.example docker/.env
# Edit docker/.env and set local-only passwords and a session secret.
docker compose --env-file docker/.env -f docker/compose.yaml --profile build run --rm roadmap-builder
docker compose --env-file docker/.env -f docker/compose.yaml up --build --detach
docker compose --env-file docker/.env -f docker/compose.yaml ps
```

Expected result: MySQL and Auth service report healthy; frontend and Roadmap service report Up. Open `http://localhost:3000`, create a local demo account, sign in, and confirm the roadmap cards render.

If one service is unhealthy, replace `<service>` with `mysql`, `auth-service`, `roadmap-service`, or `frontend`. This prints the latest 100 log lines for that service:

```powershell
docker compose --env-file docker/.env -f docker/compose.yaml logs --tail 100 <service>
```

The Maven builder writes the Spring Boot JAR into `app/roadmap-service/target`; Compose then packages it with `Dockerfile.local`. The normal multistage `Dockerfile` is retained for CI builds.

View logs or stop the stack:

1. `logs --follow` streams logs from the Compose services until you stop it with Ctrl+C.
2. `down` stops and removes containers and the Compose network. It preserves the MySQL named volume.

```powershell
docker compose --env-file docker/.env -f docker/compose.yaml logs --follow
docker compose --env-file docker/.env -f docker/compose.yaml down
```

`down` preserves the database volume. Add `--volumes` only when intentionally deleting local database data. Never commit `docker/.env`.

## Files

- `compose.yaml` — service definitions, environment wiring, health checks, and the Maven builder profile.
- `.env.example` — safe template for local configuration; copy it to `.env` before running.

See the [application overview](../app/README.md) and the root [project guide](../README.md).
