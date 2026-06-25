# 2. Use LangGraph over CrewAI / AutoGen

Date: $(date +%Y-%m-%d)

## Status
Accepted

## Context
The agent orchestration space has three serious contenders: LangGraph, CrewAI, AutoGen.

## Decision
Use LangGraph.

## Consequences
- Native `StateGraph` model maps directly to incident workflows.
- First-class `interrupt()` primitive for human-in-the-loop, which we require for any destructive action.
- Checkpointing (SQLite, Postgres) lets us resume long-running incidents.
- LangSmith tracing integration gives full decision-path visibility.
- Cost: steeper learning curve than CrewAI's role abstraction. Acceptable.
