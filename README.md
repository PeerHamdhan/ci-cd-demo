# CI/CD Demo: Ktor Payment Validation Service

A small Kotlin/Ktor API that validates payment requests. Pull requests and pushes to `main` run lint and tests in CI; `v*` tags build and push a Docker image to GHCR, create a GitHub Release and deploy over Tailscale and SSH.

[![CI](https://github.com/Peer-Hamdhan/ci-cd-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/Peer-Hamdhan/ci-cd-demo/actions/workflows/ci.yml)

Scaffolded with the Ktor Project Generator; the application, tests, lint setup and pipelines were added afterwards.

## Pipeline

```mermaid
flowchart LR
    PR["Pull request or push to main"] --> CI["CI: Spotless, Detekt, build and test"]
    TAG["Tag v*"] --> REL["Release: build, test and installDist"]
    REL --> IMG["Push Docker image to GHCR"]
    IMG --> GHR["Create GitHub Release"]
    GHR --> DEP["Deploy over Tailscale and SSH"]
```

- **CI** (`.github/workflows/ci.yml`): runs on pull requests and pushes to `main`; sets up JDK 21 (Temurin) and Gradle, runs `./gradlew spotlessCheck detekt`, then `./gradlew build`.
- **Release** (`.github/workflows/release.yml`): runs on `v*` tags; tests and builds the distribution, pushes a Docker image to GHCR tagged with the tag and `latest`, creates a GitHub Release with generated notes, then joins Tailscale and deploys over SSH by pulling the image and restarting the `app` container on port 8080.

## Tech stack

- Kotlin 2.4.20, Ktor (Netty), kotlinx.serialization, Logback
- Gradle 9.9.2 (wrapper), JDK 21
- Spotless 8.11.0 (ktlint), Detekt 2.0.0-alpha.6
- Docker, GitHub Actions, GitHub Container Registry, Tailscale
- Tests with `kotlin.test` and the Ktor test host

## API

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Returns `OK` |
| `POST /payments/validate` | Validates a payment request and returns `{ "valid": boolean, "message": string or null }` |

Validation rules for `/payments/validate`:

- `amount` must be greater than 0
- `amount` must not exceed 10,000,000
- `currency` must be `INR`, `USD` or `AED` (case-insensitive)

Example:

```bash
curl -X POST http://localhost:8080/payments/validate \
  -H 'Content-Type: application/json' \
  -d '{"amount":5000,"currency":"INR"}'
```

Response:

```json
{"valid":true,"message":null}
```

An invalid request returns `"valid":false` with a `message` explaining why.

## Run locally

Requires JDK 21. The Gradle wrapper is included.

```bash
./gradlew run                  # starts the server on http://localhost:8080
./gradlew test                 # runs tests
./gradlew build                # builds and runs tests
./gradlew spotlessCheck detekt # lint and static analysis
```

Docker image (based on `eclipse-temurin:21-jre`, exposes port 8080):

```bash
./gradlew installDist
docker build -t ci-cd-demo .
docker run -p 8080:8080 ci-cd-demo
```

## Required GitHub secrets

| Secret | Purpose |
|--------|---------|
| `TAILSCALE_AUTHKEY` | Authenticate the deploy job to Tailscale |
| `SSH_PRIVATE_KEY` | Private key used to SSH to the deploy server |
| `SSH_USER` | SSH username on the deploy server |
| `SERVER_HOST` | Hostname or address of the deploy server |

The release job also uses the automatic `GITHUB_TOKEN` to log in to GHCR and create the GitHub Release.
