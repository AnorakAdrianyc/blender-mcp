# BlenderMCP Monorepo

This repository hosts two complementary, production-ready projects:

- blender-mcp — A Model Context Protocol (MCP) server and Blender addon that lets AI agents (e.g., Claude, Cursor MCP) control Blender for scene inspection, modeling, materials, lighting, and rendering workflows.
- cursor-github-agent — A FastAPI service with a background agent that integrates GitHub webhooks and Anthropic Claude for automated code analysis, PR reviews, issue triage, and code/documentation generation.

The work in this repo established end‑to‑end, AI‑assisted development and 3D workflows, with clear setup, deployment, and examples for both local and containerized environments.

---

## Contents

- blender-mcp/
  - addon.py — Blender addon that opens a socket server inside Blender
  - src/blender_mcp/server.py — MCP server implementation that bridges Claude/Cursor with Blender
  - assets/ — Visual assets for the addon
  - pyproject.toml, uv.lock — Python packaging via uv

- cursor-github-agent/
  - src/cursor_github_agent/
    - main.py — FastAPI app, endpoints, webhooks, health
    - background_agent.py — Redis‑backed async task processor
    - github_service.py — PyGithub wrapper (PRs, issues, files, comments)
    - ai_service.py — Anthropic Claude integration (reviews, summaries, generation)
    - models.py — Pydantic models and enums
    - config.py — pydantic‑settings configuration
  - Dockerfile, docker-compose.yml, nginx.conf — Containerized deployment
  - scripts/setup.py — One‑shot setup (env, dev deps, hooks)
  - README.md, EXAMPLES.md — Detailed docs and usage examples
  - start.py — Local development launcher

---

## What Was Implemented

### blender-mcp
- Socket server running inside Blender via addon.py
- MCP server exposing structured tools for:
  - Object creation, transforms, deletion
  - Material and lighting manipulation
  - Scene inspection and export of metadata/screenshots
  - Safe, sandboxed execution of Blender Python snippets
- Cursor and Claude Desktop integration instructions (MCP configuration JSON)
- Environment variable configuration for host/port

### cursor-github-agent
- FastAPI application with:
  - Health endpoint reporting background agent and third‑party connectivity
  - GitHub webhook endpoint (pull_request, issues, push) with HMAC verification
  - Task endpoints: start code analysis, query task status, list tasks
  - Manual triggers for PR and Issue analyses
- Background agent:
  - Redis ZSET priority queue (lower score = higher priority)
  - Task lifecycle management (pending → in_progress → completed/failed)
  - Fault‑tolerant execution with structured error reporting
  - Actions: code_review, pr_analysis, issue_analysis, code_generation, documentation
- GitHub service:
  - Repository, PR, Issue fetch
  - Changed files and file content retrieval
  - Commenting on PRs/issues and applying labels
- Anthropic Claude service:
  - PR and issue analysis prompts with JSON‑structured responses
  - Code review, documentation, and commit message generation
  - Simple connectivity self‑test
- Containerization:
  - Dockerfile and docker‑compose with Redis and optional Nginx reverse proxy
  - Healthcheck, CORS, and basic rate limiting via Nginx
- Developer experience:
  - uv for packaging and virtualenv management
  - pydantic‑settings and .env for config
  - scripts/setup.py to bootstrap dev env, generate secrets, install dev tools
  - EXAMPLES.md with curl/Python usage, webhook payloads, CI samples

---

## Architecture

```
Cursor IDE/Clients ──► FastAPI (main.py) ──► Background Agent ──► Redis
        │                     │                    │
        │                     ├──► GitHubService ──► GitHub API
        │                     └──► AIService ──────► Anthropic Claude

Claude/Cursor MCP ──► blender-mcp MCP Server ──► Blender Addon (socket)
```

Key design choices:
- Async I/O using FastAPI + httpx; background work is offloaded to an event loop task with Redis coordination.
- Strong typing with Pydantic models and enums; explicit error propagation.
- Clear boundaries between API, services (GitHub/AI), and worker logic.
- Minimal assumptions about repository layout to support multiple orgs/projects.

---

## Prerequisites

- Windows/macOS/Linux
- Python 3.11+
- uv package manager
- Redis (for cursor-github-agent background tasks)
- GitHub personal access token (repo scope for PR/issue operations)
- Anthropic API key (for Claude)
- Blender 3.0+ (for blender-mcp)

---

## Quick Start

### blender-mcp
```
cd blender-mcp
uv sync
uv run python main.py

# Install addon.py into Blender: Edit → Preferences → Add-ons → Install…
# Configure MCP in Cursor or Claude Desktop per README instructions.
```

### cursor-github-agent
```
cd cursor-github-agent
python scripts/setup.py   # creates .env, installs dev deps and git hooks
# Edit .env with: GITHUB_TOKEN, GITHUB_WEBHOOK_SECRET, ANTHROPIC_API_KEY

# Start Redis
docker run -d -p 6379:6379 --name redis redis:alpine

# Run API
python start.py

# Docs: http://localhost:8000/docs
# Health: http://localhost:8000/health
```

Docker Compose (API + Redis + optional Nginx):
```
cd cursor-github-agent
docker compose up -d --build
```

---

## Key Endpoints (cursor-github-agent)

- GET /health — Service, Redis, GitHub, Claude status
- POST /webhooks/github — Webhook entry (pull_request, issues, push)
- POST /analyze/code — Start code/file analysis task
- POST /analyze/pr/{owner}/{repo}/{pr_number}?post_comment=true — Analyze PR
- POST /analyze/issue/{owner}/{repo}/{issue_number}?add_labels=true — Analyze issue
- GET /tasks/{task_id} — Query task status/results
- GET /tasks — List pending tasks

See EXAMPLES.md for curl and Python client examples, plus CI and webhook payloads.

---

## Security

- GitHub HMAC signature verification on webhooks
- Config via environment variables and secrets
- Optional Nginx reverse proxy with TLS and basic rate limiting
- Input validation with Pydantic; explicit error handling

---

## Development

Recommended workflow:
```
# Lint / type check / tests (dev tools installed by setup.py)
uv run ruff check src/
uv run mypy src/
uv run pytest
```

Project conventions:
- Strong typing, small focused modules
- Guard clauses, early returns, and clear error messages
- Keep prompts and model selections centralized in ai_service.py

---

## Publishing to GitHub

```
cd D:\BlenderMCP
git init
git remote add origin https://github.com/AnorakAdrianyc/blender-mcp.git
git checkout -b master
git add .
git commit -m "Initial commit: BlenderMCP + Cursor GitHub Agent"
git push -u origin master --force   # use with caution
```

Repository reference: `https://github.com/AnorakAdrianyc/blender-mcp`

---

## References

- BlenderMCP (public repo landing): `https://github.com/AnorakAdrianyc/blender-mcp`
- Anthropic Claude (model integration): `https://docs.anthropic.com/`
- FastAPI docs: `https://fastapi.tiangolo.com/`
- Redis docs: `https://redis.io/documentation`
- PyGithub docs: `https://pygithub.readthedocs.io/`

---

## License

MIT License. See LICENSE file if present; otherwise assume MIT for the authored code in this repository.


