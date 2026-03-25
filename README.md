# Laravel Octane with Swoole Skill

An AI agent skill that teaches coding assistants how to configure, optimize, and deploy Laravel Octane with Swoole for high-performance production workloads.

## What This Skill Does

This skill provides procedural knowledge for AI agents working with Laravel Octane and Swoole. Octane fundamentally changes how Laravel works — the application boots once and stays in memory, handling thousands of requests per second. This skill ensures agents understand the critical differences and avoid common pitfalls.

### Topics Covered

- **Installation & Configuration** — Swoole extension, Octane config, worker/task worker tuning
- **Memory Leak Prevention** — `scoped()` vs `singleton()`, static property dangers, config mutation
- **Concurrent Tasks** — `Octane::concurrently()` for parallel I/O operations
- **Swoole Tables** — Shared in-memory state across workers via config-based table definitions
- **Ticks & Intervals** — Periodic background tasks with `Octane::tick()`
- **Warm & Flush Services** — Pre-warming services and flushing per-request state
- **Production Deployment** — Supervisor config, Nginx reverse proxy, zero-downtime reload
- **Worker Tuning** — CPU-based worker count formula, `max_requests`, memory monitoring
- **Troubleshooting** — Auth state leakage, request contamination, session issues, Carbon caching, third-party package compatibility
- **Health Checks** — Memory monitoring middleware, Prometheus metrics integration
- **Load Testing** — Benchmarking with wrk, what to watch during tests

## Installation

### Via skills CLI (skills.sh)

```bash
npx skills add neuraliq/laravel-octane-swoole
```

### Via Laravel Boost (skills.laravel.cloud)

```bash
php artisan boost:add-skill neuraliq/laravel-octane-swoole
```

### Manual

Copy the `skills/SKILL.md` file into your project's `.cursor/skills/`, `.claude/skills/`, or equivalent agent skills directory.

## Compatibility

| Agent | Supported |
|-------|-----------|
| Claude Code | Yes |
| Cursor | Yes |
| Windsurf | Yes |
| GitHub Copilot | Yes |

## Requirements

- Laravel 11+
- Swoole PHP extension (`pecl install swoole`)
- Laravel Octane package

## File Structure

```
├── skills/
│   └── SKILL.md              # Main skill definition
├── references/
│   ├── production.md         # Supervisor, Nginx, deployment scripts, health checks
│   ├── troubleshooting.md    # Common issues and debugging commands
│   └── worker-tuning.md      # Worker count formula, memory monitoring, load testing
└── README.md
```

## Key Rules

1. Always use `scoped()` instead of `singleton()` for request-dependent services
2. Never mutate static properties or `config()` at runtime
3. Always set `max_requests` to recycle workers and prevent memory leaks
4. Never use `dd()`, `die()`, or `exit()` — they kill the entire worker process
5. Use `octane:reload` for zero-downtime deploys — never restart

## License

MIT
