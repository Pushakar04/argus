# 3. Use uv over Poetry / pip-tools

Date: $(date +%Y-%m-%d)

## Status
Accepted

## Context
Python dependency management has many tools. We need fast installs and reproducible locks.

## Decision
Use uv (Astral).

## Consequences
- 10–100x faster than Poetry/pip-tools for installs and resolution.
- Built-in virtualenv management.
- Single static binary, no Python bootstrap problem.
- Newer tool (less Stack Overflow history). Acceptable given speed wins.
