# ASP.NET → Hono migration

> Move a legacy ASP.NET + SQL Server backend onto Cloudflare Workers one endpoint at a time, while the app stays fully usable.

![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

> [!NOTE]
> This was client work, so the source is private. This repo explains what it does and how it's built.

## The result

On a production CRM it moved **200+ endpoints and 130+ tables** off ASP.NET with no big-bang cutover. Users kept working the whole time, and the client couldn't tell which backend answered any given request.

## How it works

It's a strangler-fig migration. A Hono worker takes over the app's `/api/*` surface. Routes that have been ported are handled on Workers, and everything else is forwarded untouched to the legacy backend. Endpoints move across one at a time, and the passthrough shrinks until it carries no traffic and can be deleted.

```mermaid
flowchart LR
    SPA[Vite SPA] -->|/api/*| W[Hono worker]
    W -->|migrated route| R[Route handler]
    R --> DB[(D1 / Postgres)]
    W -->|not migrated yet| P[Passthrough]
    P --> L[Legacy ASP.NET]
    L --> SQL[(SQL Server)]
```

Two rules make it safe:

1. **Auth is per route, never global.** Migrated routes authenticate themselves. The passthrough does no auth, so unmigrated calls reach the legacy backend with their original token and are validated exactly as before. Both backends share the JWT secret and claim shape, so tokens work in either direction.
2. **Responses are byte-compatible.** The new routes mirror the legacy response envelope, quirks included (such as a client that keys logout off a `401` inside an HTTP 200 body). Matching only the happy path silently breaks client error handling.

## The process

1. **Scaffold the strangler worker.** Hono on Workers serves the built SPA and runs in-process with Vite in dev, so the old dev proxy goes away.
2. **Migrate the data.** A generate + apply pipeline introspects SQL Server and emits schema and data. It's a cheap, repeatable snapshot (not a live sync), refreshed until cutover.
3. **Auth round trip first.** Login and session endpoints are ported before anything else, minting tokens in the legacy .NET claim format.
4. **Test harness before writes.** Vitest runs inside real `workerd` with a real database. Each test mounts only the route under test, with forged tokens per claim set.
5. **Inventory, then port in dependency order.** Every route registration is grepped into a checklist. Reads go before writes and simple before complex, each with colocated tests.
6. **Replace platform services.** SMTP/Razor email becomes Resend + React Email, and Azure Blob becomes R2 with identical object keys, so no database rewrite is needed.
7. **Deploy and observe.** Cutover is done when passthrough traffic hits zero.

## Lessons that cost time

| Gotcha | What happens | Fix |
|---|---|---|
| Remote D1 rejects statements over 100 KB | Data loads fine locally, then fails in production | Batch inserts under ~90 KB, re-batch quote-aware at apply time |
| SQL Server compares strings case-insensitively, SQLite doesn't | GUID and email joins silently miss rows | `COLLATE NOCASE` on comparisons |
| …but `COLLATE NOCASE` can't use the primary key index | A 4k-row query became a 50-second timeout | Ship `NOCASE` covering indexes on every join key |
| Endpoint class names lie | A class called `PostLogin` was registered as `PATCH` | Inventory from route registrations, not names |
| Global auth middleware | Unmigrated endpoints get rejected before they can forward | Auth per route, passthrough registered last |

## The planning agent

Before any porting, a **migration agent** works out what there is to move. It's a Python pipeline that turns a running legacy app and its source into a rebuild plan:

```mermaid
flowchart LR
    A[1. Crawl<br/>Playwright logs in and<br/>spiders every page] --> B[2. Code read<br/>cluster the .sln by<br/>endpoint domain]
    B --> C[3. Plan<br/>Claude Code writes a<br/>structured plan per cluster]
    C --> D[4. Assemble<br/>validate dependencies,<br/>topo-sort, render docs]
    D --> E[5. CLAUDE.md<br/>implementer guide for<br/>the new codebase]
```

- **Crawl** captures screenshots, DOM, forms and raw API responses for every screen.
- **Plan** runs `claude -p` per cluster and returns validated JSON (Pydantic): tables, server functions, routes, auth requirements and constraints.
- **Assemble** checks the dependency graph, orders the work and writes `plan.md`, per-cluster docs with the matching screenshots, and a kickoff prompt.
- It runs on a **LangGraph** state machine with checkpointing, so a crashed run resumes where it stopped. It can pause for human review of the plan before writing the final guide, and it has a **Streamlit** UI and an eval harness.

## Stack

**Migration:** Hono, Cloudflare Workers, D1 / Postgres, Drizzle, Vitest + `@cloudflare/vitest-pool-workers`, Resend, React Email, R2
**Planning agent:** Python, Playwright, LangGraph, Pydantic, Claude Code, Streamlit
