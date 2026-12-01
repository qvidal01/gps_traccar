---
runbook: true
repo: gps_traccar
status: paused
type: docs
updated: 2026-12-01
health: unknown
deploy: GitHub Pages via MkDocs in .github/workflows/docs.yml; no Traccar host in-repo
next: publish the root topic pages in the MkDocs nav (docs/api.md is still a stub)
owner: personal
verdict: archive
---

# gps_traccar — Runbook

## Purpose

Notes for running the Traccar GPS tracking platform: architecture, install, configuration, databases, scaling, devices, protocols, and troubleshooting. Most root pages are upstream Traccar documentation (Apache-2.0, Anton Tananaev and contributors). `README.md`, `architecture.md`, `INSTALL.md`, `OPERATIONS_RUNBOOK.md`, and the MkDocs site are Quinn Vidal's additions under the same licence (`NOTICE`). There is no application source here. It is an unofficial companion and is not affiliated with Traccar.

## Stack

- This repo: Markdown and MkDocs Material (`mkdocs.yml`). CI is `.github/workflows/docs.yml` (Python 3.11, `pip install mkdocs-material`).
- Documented server (upstream, not built here): Java (Netty, Jetty, Liquibase, JDBC), React + Material UI web app, SQL database. H2 is test-only; production notes use MySQL or PostgreSQL/TimescaleDB via `conf/traccar.xml`. Default UI/API port is 8082. Device ports are in `protocollist.md`.

## Where it runs

Configured docs URL: `https://qvidal01.github.io/gps_traccar/`. Git remote: `https://github.com/qvidal01/gps_traccar`. No `CLAUDE.md`. No live Traccar hostname or client environment is named. README says Traccar can run on-prem or in the cloud. Install notes cover Docker, a Linux `.run` package (files under `/opt/traccar`), and an Ubuntu example in `install-digitalocean.md`.

## Run / deploy

Docs site (what CI runs). Pages publish only when `docs/**`, `mkdocs.yml`, or the workflow file changes on `main` or `master`, or via `workflow_dispatch`. Root `*.md` edits do not trigger it.

```bash
pip install mkdocs-material
mkdocs serve
mkdocs build
```

The workflow uploads `site/` and deploys with `actions/deploy-pages@v4` to the `github-pages` environment. Whether Pages is actually published is unknown.

Traccar itself is not started by this repo. Docker quick start from the README (`docker.md` adds volumes and a production database):

```bash
docker run --name traccar --restart unless-stopped -p 80:8082 -p 5000-5300:5000-5300 -p 5000-5300:5000-5300/udp traccar/traccar:latest
```

Linux installer (`linux.md`): `sudo ./traccar.run`, then `sudo systemctl start traccar`. UI: `http://<server-ip>:8082` (`quickstart.md`).

## Health & recovery

Health of GitHub Pages and of any Traccar process is unknown from this repo.

Docs: rerun the Documentation workflow, or `mkdocs build` locally. A broken root page will not fail that workflow, because those paths are excluded.

Traccar: follow `OPERATIONS_RUNBOOK.md`. It maps API 5xx, device connect failures, decode errors, CPU/memory pressure, notification failures, and database growth to `secureconnection.md`, `servertroubleshooting.md` (legacy `severtroubleshooting.md`), `optimization.md` (legacy `optimzation.md`), `horizontalscaling.md`, and `notification.md`. Staging check recorded there: `curl -f http://localhost:8082/api/server` (expect HTTP 200 and JSON). Log path it cites: `/opt/traccar/logs`.

## Current status

`git log --oneline -30` ends at `a4a3d04` (2026-09-02), `docs(legal): relicense to Apache-2.0 with Traccar attribution`. That is 90 days before 2026-12-01, so this repo is paused. The prior commits are `2cf7b7a` (2026-08-22, proprietary AIQSO licence, TASK-1414; superseded by the relicense) and `87a02bc` (2026-07-16, fleet runbook). The MkDocs site, getting-started page, API stub, and Pages workflow landed on 2026-01-28. `docs/api.md` still says "Add API documentation here." The nav is only Home, Getting Started, and that stub; the long-form pages stay at the repo root. `IMPLEMENTATION_NOTES.md` still lists follow-ups, while `CHANGELOG.md` records several of them as already written, so that list may be stale. No Odoo project is named.

Verdict reason: paused documentation with no in-repo server; no sibling folder under ~/projects is named for Traccar or GPS, and the ops notes are unique enough to keep.

## Links

- Repository: https://github.com/qvidal01/gps_traccar
- Configured docs site: https://qvidal01.github.io/gps_traccar/
- Upstream docs: https://www.traccar.org/documentation/
- Upstream server: https://github.com/traccar/traccar
- `OPERATIONS_RUNBOOK.md`, `INSTALL.md`, `docker.md`, `architecture.md`, `NOTICE`, `docs/api.md`, `traccarapi.md`
- No Odoo project is named in CLAUDE.md or docs.
