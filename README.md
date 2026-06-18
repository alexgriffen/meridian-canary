# meridian-canary

> Part of the [Meridian](https://github.com/alexgriffen/meridian) billing & revenue platform — split out as its own repository.

End-to-end canary that exercises the public API on a steady cadence so SLO/observability tooling has a baseline runtime signal.

**Type:** service · **Owner:** @platform-api

## Depends on

Imports the following Meridian packages (cross-repo edges):

- [`@meridian/otel`](https://github.com/alexgriffen/meridian-otel)

## Development

This repository is consumed as a git submodule of the [`meridian`](https://github.com/alexgriffen/meridian) umbrella repo,
which provides the pnpm workspace, Postgres, migrations, and docker-compose to run it end to end:

```bash
git clone --recurse-submodules https://github.com/alexgriffen/meridian
cd meridian && docker compose up --build
```
