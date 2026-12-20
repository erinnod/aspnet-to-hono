# ASP.NET → Hono migration

How I moved an old ASP.NET + SQL Server backend onto Cloudflare Workers without taking the app down.

This was client work, so the code is private. This repo is a write-up of the approach.

I've now used it on three production apps. The biggest was a CRM with 200+ endpoints and 130+ tables, and people kept using the app the whole time.

## The idea

A Hono worker sits in front of the app's `/api/*` routes. If an endpoint has been moved over, the worker handles it. If it hasn't, the request gets passed straight through to the old backend. You move endpoints over one at a time, and once nothing is going to the old backend any more, you delete the passthrough.

```mermaid
flowchart LR
    SPA[Frontend] -->|/api/*| W[Hono worker]
    W -->|moved| R[New route]
    R --> DB[(D1 / Postgres)]
    W -->|not moved yet| P[Passthrough]
    P --> L[Old ASP.NET backend]
    L --> SQL[(SQL Server)]
```

Two things make it work:

1. Auth goes on each moved route, not globally. If it were global, requests for endpoints that haven't moved yet would get blocked before they could be passed through. Both backends use the same JWT secret, so a token from one works on the other.
2. The new endpoints return exactly what the old ones did, including the weird bits. The old frontend logged people out based on a 401 inside a 200 response, so that had to be copied too.

## The order I did it in

1. Put the worker in front of the app.
2. Copy the data across with a script that reads the SQL Server schema and writes it all out. It's a snapshot, so I re-ran it whenever I needed fresh data.
3. Move login and session first, because everything else needs them.
4. Write tests before touching anything that writes data. Vitest runs in the real Workers runtime against a real database, with no mocks.
5. List every endpoint from the actual route config, then move reads before writes, simple ones first.
6. Swap out the old services. Email moved to Resend, and file storage went from Azure Blob to R2 with the same file paths, so the database didn't need changing.
7. Deploy, and watch how much traffic still goes through the passthrough.

## Things that caught me out

- D1 won't run a statement over 100 KB. It was fine locally, then failed on the real load. I had to batch the inserts under about 90 KB.
- SQL Server ignores case when it compares text and SQLite doesn't, so joins on GUIDs and emails quietly lost rows. Adding `COLLATE NOCASE` fixed that...
- ...but then the query couldn't use the primary key index, and a query over about 4,000 rows took 50 seconds. Adding `NOCASE` indexes on the join columns fixed it.
- An endpoint class called `PostLogin` was actually registered as `PATCH`. Don't trust the names, go off the route config.

## The planning agent

Before moving anything, I wanted to know what was actually there, so I built an agent for that too. It's a Python pipeline that:

1. logs into the running app with Playwright and goes through every page, saving screenshots, forms and API responses
2. reads the `.sln` and groups the code by area
3. runs Claude Code on each group to write a plan (tables, routes, auth, anything to watch out for) as validated JSON
4. checks how the groups depend on each other and puts it all in order
5. writes a CLAUDE.md for whoever, or whatever, builds the new version

It runs on LangGraph, so if it crashes it picks up where it left off. It can also pause so I can check the plan before it carries on, and it has a Streamlit UI.

## Turning it into skills

After the first app I turned the method into a set of Claude Code skills, so the next migration didn't start from scratch:

- one with the overall method and everything that caught me out
- one that wires a new Hono worker into a project
- one that moves the SQL Server schema and data, using scripts
- one that lists every endpoint still to move and flags anything that's drifted

They also cover the parts around the endpoints: files from Azure Blob to R2, background jobs (HangFire and Azure Functions) to Cron Triggers, and a runbook for the final cutover. I used them on two more apps after the CRM.

## Stack

Claude Code skills, Hono, Cloudflare Workers, D1 / Postgres, Drizzle, Vitest, Resend, R2. The planning agent uses Python, Playwright, LangGraph, Pydantic, Claude Code and Streamlit.
