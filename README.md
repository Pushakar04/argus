# Argus

> Autonomous SRE incident response agent.
> Watches your infra. Investigates alerts. Proposes (and with approval, executes) remediation.

Named after Argus Panoptes — the hundred-eyed watcher of Greek myth.

[![CI](https://github.com/Pushakar04/argus/actions/workflows/ci.yml/badge.svg)](https://github.com/Pushakar04/argus/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-0.2-purple)

---

## Why this exists

On-call engineers waste hours triaging the same five classes of incident:
high CPU, memory leaks, queue lag, cache stampedes, dependency timeouts.
Argus is the first responder — it pulls the metrics, reads the logs,
correlates against the runbook, and proposes a fix before you finish your coffee.
Destructive actions always require human approval.

## Core capabilities (in progress)

- [ ] LangGraph `StateGraph` with conditional edges and checkpointing
- [ ] Tools: `query_prometheus`, `fetch_loki_logs`, `search_runbook`, `restart_service`, `post_slack_message`, `create_incident_report`
- [ ] FAISS-backed runbook semantic search
- [ ] Human-in-the-loop via LangGraph `interrupt()` before any destructive action
- [ ] Multi-agent architecture: Investigator → Remediator → Orchestrator
- [ ] Real local observability stack (Prometheus + Grafana + Loki + sample app)
- [ ] FastAPI service: `POST /api/v1/alerts`, `GET /api/v1/incidents/{id}`
- [ ] Async tool execution, tenacity retries, timeouts
- [ ] Prompt injection hardening, tool permission model (read vs destructive)
- [ ] LangSmith tracing

## Architecture

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) and [`docs/adr/`](./docs/adr/).

## Local setup

```bash
docker compose up -d
uv sync
# instructions added Week 1 Day 2
