# docker-buildlab-selfapp

> A containerised three-tier Java web app (Nginx → Spring Boot → MySQL) with RabbitMQ
> messaging, built with multi-stage Dockerfiles and orchestrated with Docker Compose.
> Every service has a health check and starts only when its dependencies are healthy.
> The app image ships only a JRE and the compiled `.jar` and runs as a non-root user.
> Secrets stay in a git-ignored `.env`. Runs on any machine with Docker, including Apple Silicon Macs.
> A GitHub Actions pipeline tests every change, builds multi-arch images, scans them with
> Trivy and deploys them to Minikube.

[![CI](https://github.com/alexiglesias/docker-buildlab-selfapp/actions/workflows/ci.yml/badge.svg)](https://github.com/alexiglesias/docker-buildlab-selfapp/actions/workflows/ci.yml)
[![Security scan](https://github.com/alexiglesias/docker-buildlab-selfapp/actions/workflows/security.yml/badge.svg)](https://github.com/alexiglesias/docker-buildlab-selfapp/actions/workflows/security.yml)
[![docker](https://img.shields.io/badge/docker%20compose-v2-blue)](https://docs.docker.com/compose/)
[![services](https://img.shields.io/badge/services-4-brightgreen)](./docker-compose.yml)
[![java](https://img.shields.io/badge/java-17-orange)](https://adoptium.net/)
[![spring boot](https://img.shields.io/badge/spring%20boot-3.3-brightgreen)](https://spring.io/projects/spring-boot)
[![mysql](https://img.shields.io/badge/mysql-8.0-blue)](https://www.mysql.com/)
[![rabbitmq](https://img.shields.io/badge/rabbitmq-3.13-orange)](https://www.rabbitmq.com/)
[![license](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

## What's in here

A small Spring Boot user-management app, written for this project, packaged as Docker
images and wired together with Docker Compose. Nginx is the entry point and
reverse-proxies every request to the Spring Boot app, which stores users in MySQL on a
named volume. Logging in as an admin lets you add and delete users; a regular user can
only view the list. Every time a user is added, the app publishes a `user.created`
event to RabbitMQ and a listener in the app consumes and logs it.

The app image is built in two stages, so Maven, the JDK and the source code never reach
the image that runs. Compose starts the services in dependency order using health
checks, and Hibernate creates the database table on first start, so there is no schema
to import.

## Requirements

- **Docker Engine 24+** or **Docker Desktop**, with the **Compose v2** plugin
  (`docker compose version` should work)
- **~2 GB free RAM** for the four containers
- **Ports 80 and 15672 free** on the host
- *Optional:* a **Docker Hub** account, to publish the images

No local Java or Maven installation is needed: the build runs inside a container.

## Architecture

### Request and messaging flow (run time)

```mermaid
%%{init: {'flowchart': {'curve': 'linear', 'nodeSpacing': 40, 'rankSpacing': 50}}}%%
flowchart TD
    BR["<b>Browser</b><br/>your machine"]

    subgraph NET["Docker bridge network · self-net"]
        direction TB
        WEB["<b>selfweb · Nginx 1.27</b><br/>reverse proxy · :80"]
        APP["<b>selfapp · Spring Boot 3.3</b><br/>Java 17 JRE · :8080"]
        DB["<b>selfdb · MySQL 8.0</b><br/>selfapplite DB · :3306"]
        MQ["<b>selfmq · RabbitMQ 3.13</b><br/>queue user.created · :5672"]
    end

    VOL[("selfdb-data<br/>named volume")]

    BR -->|"HTTP :80"| WEB
    BR -->|"management UI :15672"| MQ
    WEB -->|"proxy_pass :8080"| APP
    APP -->|"JDBC :3306"| DB
    APP <-->|"AMQP :5672<br/>publish / consume"| MQ
    DB --- VOL

    classDef host fill:#F1EFE8,stroke:#5F5E5A,stroke-width:1px,color:#2C2C2A
    classDef tier fill:#E1F5EE,stroke:#0F6E56,stroke-width:1px,color:#04342C
    classDef msg fill:#EEEDFE,stroke:#534AB7,stroke-width:1px,color:#26215C
    class BR,VOL host
    class WEB,APP,DB tier
    class MQ msg
    style NET fill:transparent,stroke:#888780,stroke-width:1px,stroke-dasharray:5 5,color:#888780
    linkStyle default stroke:#888780,stroke-width:1.5px
```

All four containers share the `self-net` bridge network and reach each other by service
name through Docker's internal DNS: Nginx forwards to `selfapp:8080`, and the app
connects to `selfdb` and `selfmq` through environment variables. From the host, only
two ports are reachable: 80 (Nginx) and 15672 (the RabbitMQ management UI). MySQL
(3306) and AMQP (5672) stay inside the network. MySQL data lives in the `selfdb-data`
volume and survives container restarts and rebuilds.

### Build flow (build time)

```mermaid
%%{init: {'flowchart': {'curve': 'linear', 'nodeSpacing': 30, 'rankSpacing': 60}}}%%
flowchart LR
    SRC["<b>Build context</b><br/>pom.xml + src/"]

    subgraph S1["Stage 1 · BUILD · maven:3.9-eclipse-temurin-17 · build platform"]
        direction TB
        D1["COPY pom.xml<br/>mvn dependency:go-offline<br/><i>cached layer</i>"]
        D2["COPY src<br/>mvn clean package"]
        D1 --> D2
    end

    subgraph S2["Stage 2 · RUNTIME · eclipse-temurin:17-jre-jammy"]
        direction TB
        R1["COPY --from=BUILD app.jar<br/>non-root user 1001<br/>HEALTHCHECK"]
    end

    IMG["<b>selfapp-lite:v1</b><br/>JRE + app.jar only"]

    SRC --> D1
    D2 -->|"app.jar"| R1
    R1 --> IMG

    classDef host fill:#F1EFE8,stroke:#5F5E5A,stroke-width:1px,color:#2C2C2A
    classDef play fill:#EEEDFE,stroke:#534AB7,stroke-width:1px,color:#26215C
    class SRC,IMG host
    class D1,D2,R1 play
    linkStyle default stroke:#888780,stroke-width:1.5px
```

Dependencies are downloaded in their own layer, before the source code is copied in.
Changing a Java file therefore only rebuilds the last layers, and Maven does not
re-download every dependency on each build.

Stage 1 runs on the build machine's own CPU (`FROM --platform=$BUILDPLATFORM`). A `.jar`
is the same on Intel and ARM, so a multi-arch build compiles it once, natively, and only
the small runtime stage is emulated.

### Service responsibilities

| Service | Image | Port | Role |
|---|---|---|---|
| `selfweb` | built from `web/` (Nginx 1.27 Alpine) | 80 → host | Reverse proxy, the entry point for the app |
| `selfapp` | built from `app/` (multi-stage, JRE 17) | 8080 (internal) | Spring Boot app: login, list, add and delete users, publish and consume events |
| `selfdb` | `mysql:8.0` | 3306 (internal) | `selfapplite` database on the `selfdb-data` volume |
| `selfmq` | `rabbitmq:3.13-management-alpine` | 5672 (internal), 15672 → host | Message broker for `user.created` events, with the management UI |

## Quick start

```bash
# 1. Clone the repo
git clone https://github.com/alexiglesias/docker-buildlab-selfapp.git
cd docker-buildlab-selfapp

# 2. Create your .env from the template and set your own passwords
cp .env.example .env

# 3. Build both images (the first build downloads Maven dependencies)
docker compose build

# 4. Start the full stack in the background
docker compose up -d

# 5. Check that all four containers are healthy
docker compose ps

# 6. Open the application and log in (see credentials below)
open http://localhost        # macOS; on Linux use xdg-open, or just open the URL in your browser
```

On the first start MySQL initialises its data directory before it reports healthy, so
the whole stack takes around a minute to come up. Compose waits for each service
automatically.

## Application credentials

Demo-only users, held in memory by Spring Security:

| Username | Password | Role | Can do |
|---|---|---|---|
| `admin_self` | `admin_self` | ADMIN | View, add and delete users |
| `test_self` | `test_self` | USER | View the user list |

The RabbitMQ management UI at `http://localhost:15672` uses `RABBITMQ_USER` and
`RABBITMQ_PASS` from your `.env`.

## Messaging with RabbitMQ

When an admin adds a user, the app saves it to MySQL and then publishes a message to
the `user.created` queue. `UserCreatedListener`, running in the same app, consumes the
message and logs it. If RabbitMQ is unavailable, the user is still saved and the app
logs a warning instead of failing the request.

```bash
# After adding a user in the web UI, see the event being consumed
docker compose logs selfapp | grep user.created
```

In the management UI, open **Queues → user.created** to see the message rate. The
queue itself stays at zero messages, because the listener consumes each one
immediately.

The queue is declared durable, but the broker has no volume, so queues and messages
are recreated from scratch after `docker compose down`. That is intentional for a
demo; a persistent broker would mount a volume at `/var/lib/rabbitmq`.

## Health checks

Every service defines a health check, and Compose uses them to order startup:

| Service | Defined in | Check |
|---|---|---|
| `selfdb` | `docker-compose.yml` | `mysqladmin ping` over TCP (`127.0.0.1`), so it passes only once the real server is up, not the temporary one MySQL runs during initialisation |
| `selfmq` | `docker-compose.yml` | `rabbitmq-diagnostics ping` |
| `selfapp` | `app/Dockerfile` | Spring Boot Actuator at `/actuator/health`, which also includes the database and RabbitMQ connections |
| `selfweb` | `web/Dockerfile` | Requests `/` from Nginx |

```bash
docker inspect --format '{{.Name}} {{.State.Health.Status}}' selfdb selfmq selfapp selfweb

# Failure test: stop the broker and watch the app report DOWN
docker compose stop selfmq
curl http://localhost/actuator/health     # {"status":"DOWN"}
docker compose start selfmq
```

Through Nginx (port 80), `/actuator/health` and `/login` are the only endpoints reachable without logging in. `/actuator/prometheus` (metrics for [observability-selfapp](https://github.com/alexiglesias/observability-selfapp)) needs no login either, but only inside the Docker network: Nginx returns 404 for it on port 80.

## Verifying the multi-stage build

```bash
# Compare the final app image with the Maven image it was built from
docker images | grep -E 'selfapp-lite|maven'

# Confirm there is no Maven and no source code in the runtime image
docker run --rm --entrypoint sh ${DOCKERHUB_USER:-yourname}/selfapp-lite:v1 -c 'ls /app; which mvn || echo "no maven"'

# Confirm the app runs as a non-root user
docker compose exec selfapp id
```

The runtime image contains only the JRE and `app.jar`, and `id` reports `uid=1001`.

## Configuration

All settings come from `.env`, which Compose reads automatically. `.env` is git-ignored;
`.env.example` is the committed template. Compose stops with a clear error if a
required password is missing.

| Variable | Default | Purpose |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | *required* | MySQL root password |
| `DB_NAME` | `selfapplite` | Database name, created on first start |
| `DB_USER` | `selfuser` | Application database user |
| `DB_PASS` | *required* | Application database password |
| `RABBITMQ_USER` | `selfmq` | RabbitMQ user for the app and the management UI |
| `RABBITMQ_PASS` | *required* | RabbitMQ password |
| `DOCKERHUB_USER` | `yourname` | Docker Hub namespace used in the image tags |

The app receives these as `DB_*` and `MQ_*` environment variables and resolves them in
`application.properties`.

## CI/CD

Three GitHub Actions workflows in [`.github/workflows/`](./.github/workflows) take a change
from a pull request to a running deployment. Everything runs on GitHub's free tier, except
the deploy, which runs on a self-hosted runner on my Mac.

```mermaid
%%{init: {'flowchart': {'curve': 'linear', 'nodeSpacing': 30, 'rankSpacing': 45}}}%%
flowchart LR
    PR["Pull request<br/>or push to main"] --> CI["<b>ci.yml</b><br/>mvn test<br/>build amd64 + arm64"]
    CI -->|"main only:<br/>push :sha + :latest"| HUB[("Docker Hub")]
    CI -->|"after success<br/>on main"| SEC["<b>security.yml</b><br/>Trivy scan of :sha<br/>+ weekly rescan"]
    SEC --> TAB["Security tab"]
    BTN["Run workflow<br/>(manual)"] --> CD["<b>cd.yml</b><br/>self-hosted runner<br/>helm upgrade :sha"]
    HUB --> CD
    CD --> K8S["Minikube<br/>selfapp-prod"]
    linkStyle default stroke:#888780,stroke-width:1.5px
```

| Workflow | Runs | What it does |
|---|---|---|
| [`ci.yml`](./.github/workflows/ci.yml) | Every pull request and push to `main` | Runs the unit tests, then builds both images for `linux/amd64` and `linux/arm64`. On `main` it also pushes them to Docker Hub as `:<commit sha>` and `:latest` |
| [`security.yml`](./.github/workflows/security.yml) | After CI succeeds on `main`, every Monday, or by hand | Trivy scans both images for fixable CRITICAL and HIGH CVEs and uploads the results to **Security → Code scanning**. It reports without blocking |
| [`cd.yml`](./.github/workflows/cd.yml) | By hand only (**Actions → CD → Run workflow**) | On a self-hosted runner, upgrades the `selfapp-prod` Helm release from [k8s-selfapp-minikube](https://github.com/alexiglesias/k8s-selfapp-minikube) to the chosen `:<sha>` images, runs a smoke test and rolls back on failure |

Design choices:

- **The tested image is the deployed image.** Security scans and deploys always use the
  immutable `:<sha>` tag, never `:latest`.
- **Least privilege.** Every workflow is read-only by default; only the Trivy job may write
  to the Security tab.
- **Pinned third-party actions.** Docker's and Trivy's actions are pinned to a full commit
  SHA, so a hijacked tag can't change what runs. Trivy's actions were compromised in March
  2026 ([CVE-2026-33634](https://nvd.nist.gov/vuln/detail/cve-2026-33634)); the pinned
  version was released after the fix.
- **The self-hosted runner is closed by default.** `cd.yml` can't be started by a push or
  a pull request, pull requests from outside contributors need approval, and the runner
  only runs (`./run.sh`) while I'm deploying.
- **Deploys fail on drift.** If someone changes a Helm-managed object by hand, `helm upgrade`
  stops with a conflict instead of silently overwriting it.

**Setup** (repo **Settings → Secrets and variables → Actions**):

| Name | Kind | Value |
|---|---|---|
| `DOCKERHUB_USERNAME` | Variable | Docker Hub user. A variable, not a secret, so image names stay readable in the logs |
| `DOCKERHUB_TOKEN` | Secret | Docker Hub personal access token with Read & Write access |

**Run the tests locally** (no Java needed):

```bash
cd app && docker run --rm -v "$PWD":/src -w /src maven:3.9-eclipse-temurin-17 mvn -B test
```

**Publish by hand** (without CI): set `DOCKERHUB_USER` in `.env`, then
`docker login && docker compose build && docker compose push selfapp selfweb`. This pushes
the `:v1` tags.

| CI problem | Fix |
|---|---|
| `invalid tag "/selfapp-lite:…"` | The `DOCKERHUB_USERNAME` variable is missing from this repo. `gh variable list -R alexiglesias/docker-buildlab-selfapp` |
| The Monday security scan stops running | GitHub disables scheduled workflows in public repos after 60 days without activity. Re-enable it in **Actions → Security scan → Enable workflow**, or run `gh workflow enable security.yml` |
| CD job stays queued | The self-hosted runner is offline or lacks the `minikube` label |
| CD fails with `conflict with "kubectl-patch"` | A Helm-managed object was changed by hand. See k8s-selfapp-minikube's troubleshooting |

## Troubleshooting

| Problem | Fix |
|---|---|
| `required variable MYSQL_ROOT_PASSWORD is missing a value` | You haven't created `.env`. Run `cp .env.example .env` and set the passwords |
| `selfapp` is `unhealthy` and its logs show `Access denied for user 'selfuser'` | MySQL only reads its credentials when the volume is first created, so it still has the old password after you change `.env`. Reset it with `docker compose down -v`, then `docker compose up -d` |
| `bind: address already in use` on port 80 | Another service is using port 80. Change the mapping in `docker-compose.yml` to `"8080:80"` and open `http://localhost:8080` |
| Code changes don't show up | Rebuild the image: `docker compose up -d --build` |

## Stop / reset

```bash
docker compose stop        # stop the containers, keep them and their data
docker compose down        # remove the containers and network, keep the database volume
docker compose down -v     # also delete the selfdb-data volume (wipes all users)
```

## Project layout

```
docker-buildlab-selfapp/
├── docker-compose.yml                # 4 services, healthchecks, self-net network, selfdb-data volume
├── .env.example                      # template for .env (passwords, Docker Hub user)
├── .github/workflows/                # ci.yml, security.yml, cd.yml (see CI/CD)
├── .gitignore                        # .env, Maven output, .DS_Store
├── LICENSE
├── app/                              # selfapp: Spring Boot application
│   ├── Dockerfile                    # multi-stage: Maven build → JRE runtime, non-root, healthcheck
│   ├── .dockerignore                 # keeps target/ and local files out of the build context
│   ├── pom.xml                       # Spring Boot 3.3: Web, JPA, Security, Actuator + Prometheus metrics, Thymeleaf, AMQP
│   ├── src/test/java/com/example/selfapplite/
│   │   └── UserControllerTest.java   # web-layer tests: login, roles, RabbitMQ fallback (mocked DB and broker)
│   └── src/main/
│       ├── java/com/example/selfapplite/
│       │   ├── SelfappLiteApplication.java  # entry point
│       │   ├── SecurityConfig.java          # form login, in-memory users, role-based access
│       │   ├── LoginController.java         # serves the login page
│       │   ├── UserController.java          # list, add, delete users; publishes user.created
│       │   ├── User.java                    # JPA entity
│       │   ├── UserRepository.java          # Spring Data repository
│       │   ├── RabbitConfig.java            # declares the durable user.created queue
│       │   └── UserCreatedListener.java     # consumes and logs user.created events
│       └── resources/
│           ├── application.properties       # DB and RabbitMQ settings from env vars, ddl-auto=update, Actuator/metrics
│           └── templates/
│               ├── index.html               # user list + admin form
│               └── login.html               # login form
└── web/                              # selfweb: Nginx reverse proxy
    ├── Dockerfile                    # nginx:1.27-alpine + config + healthcheck
    └── selfapp.conf                  # upstream selfapp:8080, forwards client headers
```

## Related projects

This repo is the base for the rest of the selfapp series:

- [`k8s-selfapp-minikube`](https://github.com/alexiglesias/k8s-selfapp-minikube):
  the same stack on Kubernetes, packaged as a Helm chart
- [`observability-selfapp`](https://github.com/alexiglesias/observability-selfapp):
  Prometheus, Grafana, Loki and Slack alerts for this app, attached to its
  network, with an end-to-end test in CI

## License

[MIT](./LICENSE)
