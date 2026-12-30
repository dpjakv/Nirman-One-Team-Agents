# Nirmaan One: architecture

This document is for engineers who change, review or deploy Nirmaan One. It covers how the system is built, the rules to follow when changing it, and what must be fixed before it holds real beneficiary data. For setup, screens and demo data, see the [README](README.md).

**Status (24 December 2026):** working prototype on synthetic data, not deployed. Do not load real data until the [P0 items](#9-known-gaps) are closed.

## 1. Overview

Nirmaan One gives each beneficiary one lifelong ID (the N1 ID) across programs that each kept their own records. It is a **modular monolith**: one Next.js application and one PostgreSQL database.

```mermaid
flowchart LR
  B[Beneficiary] -->|/join, /join/status| APP
  S[Staff] -->|screens, uploads| APP
  subgraph Host
    APP[Next.js app<br/>pages + API + domain logic]
    DB[(PostgreSQL 16)]
    OL[Ollama, optional]
  end
  APP --> DB
  APP --> OL
  APP -.->|optional| G[Gemini API]
  APP -.->|optional| M[SMTP / SMS gateway]
```

| Quality | How the design serves it |
|---|---|
| Correct identity | One ingest path, explainable scores, a person decides uncertain matches, CI fails if match quality drops |
| Privacy | Roles, consent flags, limits on what a model may see |
| Traceability | Source records are kept, and changes go to a hash-chained audit log |
| Low operating cost | One process and one database. Models, SMTP and SMS are all optional |

## 2. Stack

Versions are those resolved in `package-lock.json`.

| Layer | Choice | Why it fits |
|---|---|---|
| Web and API | Next.js 16.5 (App Router), React 19.3 | Screens and API ship as one deployable |
| Language | TypeScript 7, strict | One language, including the matcher |
| Styling and charts | Tailwind CSS 4, Radix UI, Recharts | No separate design system to maintain |
| Database | PostgreSQL 16 | Relational data, JSONB for raw portal rows, `pg_trgm` for name search |
| Local database | PGlite 0.6 | Same SQL with no install. Development and CI only |
| Data access | Drizzle ORM 0.45 | Typed schema, SQL migrations, parameterised queries |
| Authentication | Better Auth 1.7 | Email and password, sessions in our own database |
| Validation | Zod 4 | Request bodies and model output |
| Models | Gemini, Ollama or none | Every model feature has a rules-based fallback |
| Delivery | Docker, Docker Compose, GitHub Actions | Runs on one virtual machine |

This Next.js version differs from older ones. Read the guides in `node_modules/next/dist/docs/` before changing framework code, as [AGENTS.md](AGENTS.md) requires.

## 3. Code structure

| Path | Responsibility |
|---|---|
| [src/app/(app)/](src/app/%28app%29/) | Staff screens. Server Components that read through `src/lib` or run read-only SQL |
| [src/app/join/](src/app/join/) | Public sign-up and self-service |
| [src/app/api/](src/app/api/) | HTTP handlers: authorise, validate, call the domain code, respond |
| [src/components/](src/components/) | UI. Client Components only where the browser is needed |
| [src/lib/](src/lib/) | Domain logic: matching, import, eligibility, reach-out, messaging, Ask, audit |
| [src/db/](src/db/) | Schema and the single database handle |
| [drizzle/](drizzle/) | SQL migrations |
| [scripts/](scripts/), [tests/](tests/) | Demo data, seeding, match scoring, unit tests |

Dependencies point one way: `app` and `components` → `lib` → `db`.

- Every write goes through a function in `src/lib` or a route handler, never a component.
- Client Components may import only modules that are free of secrets and database access, such as `programs.ts` and `templates.ts`.
- Business rules stay out of route handlers, so scripts and tests can call them.

## 4. Main flows

### Ingest and identity

Migration, bulk upload and public sign-up all use [ingest.ts](src/lib/import/ingest.ts). **Do not add a second path that creates people.**

```mermaid
flowchart LR
  F[File or form] --> A[Adapter:<br/>canonical record] --> K{Portal ID<br/>known?}
  K -->|yes| U[Update]
  K -->|no| M[Find candidates<br/>and score]
  M -->|95% or more,<br/>no blocker| L[Link]
  M -->|60 to 95%,<br/>or blocked| R[New ID +<br/>steward review]
  M -->|below 60%| N[New ID]
  U & L & R & N --> T[(One transaction)]
```

- Scoring is Fellegi-Sunter ([matching.ts](src/lib/matching.ts)). Each field's weight is kept so a steward can see why two records matched.
- Hard rules, such as a different gender or conflicting birth dates, stop an automatic link whatever the score.
- A row that arrives with an N1 ID skips scoring and links directly. See P0-1.
- A preview runs the same code on a copy of the in-memory data and writes nothing.
- A merge moves records to the surviving ID and keeps the old ID as a pointer.

### Ask

```mermaid
flowchart LR
  Q[Question] --> G[Guard<br/>refusal rules] --> P[Planner<br/>model or rules] --> C[Compiler<br/>catalog to SQL] --> D[(Database)] --> N[Narrator<br/>figures checked]
```

The model picks from a fixed [catalog](src/lib/ask/catalog.ts). It never writes SQL, and the compiler binds every value as a parameter. To support a new question, extend the catalog. Do not give the model more freedom.

### Reach-out and messages

Ten rules create one item per person and rule. People under 18 are never emailed and get SMS only through a guardian's number. People who declined referrals are skipped when the message is a next-step invitation. Without SMTP or an SMS gateway, messages are only recorded in the Outbox.

### Live activity

Domain code writes an audit entry, then emits an in-process event. [/api/live](src/app/api/live/route.ts) streams it to open tabs with Server-Sent Events.

## 5. Data

```mermaid
erDiagram
  persons ||--o{ source_records : "known as"
  persons ||--o{ enrollments : "takes part in"
  persons ||--o{ events : "timeline"
  persons ||--o{ outreach : "contact reasons"
  persons ||--o{ messages : "received"
  source_records ||--o{ match_reviews : "uncertain match"
  batches ||--o{ enrollments : "seats"
  sites ||--o{ batches : "hosts"
```

Other tables: `programs`, `import_runs`, `audit_log`, `ask_log`, and Better Auth's `user`, `session`, `account` and `verification`.

- `persons` holds the best current value of each field. `source_records` keeps the raw and normalised row it came from, so matching can be explained.
- Unique keys make imports repeatable: `(portal, portal_record_id)`, `(program, ref)` and `(n1_id, rule_id)`.
- The relationships above are **by convention**. Only the Better Auth tables have foreign keys today (P2-1).
- Change the schema in [schema.ts](src/db/schema.ts), generate a migration with `npx drizzle-kit generate`, and commit both. Never edit a migration that has been applied. Migrations run when the app first uses the database.

## 6. Security and privacy

The registry holds names, birth dates, phone numbers and guardian details, many belonging to children. Treat all of it as sensitive.

### Trust boundaries

| Boundary | In place | Missing |
|---|---|---|
| Public → app | Zod on sign-up, a per-IP limit, one error for a wrong ID or birth date | A limit that cannot be bypassed, proof of identity |
| Staff → app | Session check in every staff page and route, role checks | Program scope, MFA |
| Uploaded file → app | Staff only, preview before saving, 25 MB limit on analysis | The same limit on import, a row limit |
| App → Gemini | Fixed catalog, column masking, a pattern check for personal questions | A reliable barrier (P0-3) |
| App → database | Parameterised queries. Raw SQL fragments come only from constants | A least-privilege database user |

### Who can do what

| Capability | admin | steward | manager | viewer (funder) |
|---|:-:|:-:|:-:|:-:|
| Totals and rates | ✓ | ✓ | ✓ | ✓, small groups hidden in Ask and custom charts |
| People, export, messages, reach-out | ✓ | ✓ | ✓ | – |
| Upload | ✓ | ✓ | own program | – |
| Match review | ✓ | ✓ | ✓ | – |
| Audit trail | ✓ | ✓ | – | – |
| Edit eligibility rules | ✓ | – | – | – |

This is what the code enforces today. The README says managers are limited to their own program, but only upload applies that limit (P0-4).

### Rules for every change

1. **Authorise on the server, next to the data.** Call `requireStaff` in pages and `apiStaff` in routes. Hiding a button is not access control.
2. **Check the record as well as the role.** Ask whether this person may act on this row.
3. **Validate all input with Zod**, including form fields, route parameters and model output.
4. **Send only the fields a screen needs.** Remove personal data on the server, never in the browser.
5. **Keep user input out of `sql.raw`.**
6. **Treat model output as untrusted.** It may choose from a list. It may not run code, write SQL or save data.
7. **Audit every write and export of personal data**, without copying more personal data into the log than needed.
8. **Keep secrets in the environment**, never in the repository, the image or a `NEXT_PUBLIC_` variable.
9. **Return plain error messages** and log the detail on the server.

Use the OWASP Top 10 and OWASP ASVS Level 2 as the review checklist. India's Digital Personal Data Protection Act applies to real data, so get legal advice on consent, children's data, retention and erasure.

## 7. Deployment and operations

Target: one virtual machine running Docker Compose.

```mermaid
flowchart LR
  I[Internet] -->|HTTPS| P[Reverse proxy<br/>TLS, headers, limits] --> A[app<br/>one replica] --> D[(PostgreSQL)]
  D --> K[Encrypted<br/>off-host backup]
```

The proxy and backup are **required but not in the repository**. Compose currently publishes port 3000 directly.

**Run exactly one app replica.** These parts live in process memory:

| In memory | With a second replica |
|---|---|
| Match index and import lock | Duplicate people |
| Audit write queue | A broken hash chain |
| Live events | Staff miss updates |
| Rate-limit counters | Weaker limits |

One replica is a sound choice at this size. If it stops being enough, first move the locks to PostgreSQL advisory locks and load match candidates with SQL.

**Before going live**

- [ ] All P0 and P1 items closed
- [ ] TLS proxy in front, port 3000 not public, and `X-Forwarded-For` overwritten by the proxy
- [ ] Strong, unique `BETTER_AUTH_SECRET` and `POSTGRES_PASSWORD` (Compose falls back to `nirmaan`)
- [ ] No demo accounts. **Never run the `seed` service on a real database: it empties every table and creates accounts with a published password**
- [ ] Daily encrypted backups, with a restore tested
- [ ] Uptime alert and central logs without personal data

**CI** runs the typecheck, unit tests, a 6,000-person import with a match-quality gate (precision 98%, recall 90%) and a production build.

## 8. Engineering principles

**KISS**

- One app, one database, one ingest path, one query compiler.
- Prefer a plain function to a class, and a SQL query to a new service.
- Rules before models. Every feature must work with `LLM_PROVIDER=none`.

**YAGNI:** add these only when the trigger is real.

| Not now | Add it when |
|---|---|
| Microservices, Kubernetes | Separate teams need separate releases |
| Redis | A second replica is needed and PostgreSQL cannot do the job |
| Job queue | A real SMS or email gateway is connected. Start with a PostgreSQL table |
| Search engine, vector database | Measured `pg_trgm` search is too slow after indexing |
| Repository or service class layers | Never for their own sake |
| Public API versioning | An outside system calls the API |

**Definition of done**

- `npm run lint` and `npm test` pass.
- Changes to matching or normalising also pass `npm run eval:match`.
- Permission changes have a test for the user who must be refused.
- Schema changes include a migration.
- This document changes if a boundary, a flow or a rule here changes.

## 9. Known gaps

**Tested** means reproduced on 24 December 2026 against a scratch copy with synthetic data. **Read** means found by reading the code.

### P0: before any real data

| # | Gap | Evidence | Simplest fix |
|---|---|---|---|
| 1 | **Anyone with a school pupil's N1 ID can take over the record.** Public sign-up accepts an N1 ID without proof and overwrites the phone numbers and birth date. The attacker can then open the pupil's record, and the pupil cannot | Tested. [ingest.ts:313](src/lib/import/ingest.ts#L313), [ingest.ts:176](src/lib/import/ingest.ts#L176) | On public sign-up, use the ID only if the birth date matches. Otherwise send it to review. Never overwrite identity fields from this channel |
| 2 | **Self-service relies on ID and birth date, and its limit is easily bypassed.** Changing the `X-Forwarded-For` header avoids it | Tested. [status/route.ts:6](src/app/api/join/status/route.ts#L6) | Limit at the proxy and per N1 ID in PostgreSQL. Add a one-time code once SMS works |
| 3 | **Personal data can reach Gemini.** Names typed in lower case are not recognised as personal. Follow-up questions resend earlier ones. Import sends real values for any column with 12 or fewer distinct short values, so a small file exposes names and phones | Tested for detection and import values, without calling Gemini. Read for follow-ups. [llm.ts:19](src/lib/ask/llm.ts#L19), [llm-map.ts:35](src/lib/import/llm-map.ts#L35) | Use `ollama` or `none` with real data until fixed. Send raw values only for the status column, and drop history that concerns a person |
| 4 | **Managers can act outside their program.** A Skills manager listed, exported and updated School records | Tested. [outreach/[id]/route.ts](src/app/api/outreach/%5Bid%5D/route.ts), [export/route.ts](src/app/api/people/%5Bid%5D/export/route.ts) | Decide the intended scope, then enforce it in one shared helper used by pages and routes |
| 5 | **Funders can see personal data.** The Overview page showed a new person's name and N1 ID, and the live feed sent the N1 ID | Tested. [page.tsx:36](src/app/%28app%29/page.tsx#L36), [live/route.ts:24](src/app/api/live/route.ts#L24) | Send funders only the event type, program and time, in both places |
| 6 | **Guardian consent is assumed** whenever a guardian phone number is entered | Tested. [signup.ts:67](src/lib/signup.ts#L67) | Ask for consent explicitly. Store who gave it, when, and how it was checked |

### P1: before going live

| # | Gap | Evidence | Simplest fix |
|---|---|---|---|
| 1 | **Edited eligibility rules are ignored** by sign-up, upload and reach-out, which use the defaults in code. After the minimum age was raised to 30, a 21-year-old was still accepted | Tested. [ingest.ts:359](src/lib/import/ingest.ts#L359), [outreach.ts:91](src/lib/outreach.ts#L91) | Load rules once with `programRules()` and pass them in |
| 2 | **Profile views are not logged**, although the interface says they are | Read. [shell.tsx:116](src/components/shell/shell.tsx#L116) | Audit the view in the profile page |
| 3 | **The audit log can miss a change or be rewritten.** Entries are written after the change commits, and the hashes use no secret key | Read. [audit.ts](src/lib/audit.ts) | Write the entry in the same transaction. Store the latest hash outside the database daily |
| 4 | **No erasure or retention.** The `erased` status exists but nothing sets it | Read. [schema.ts:147](src/db/schema.ts#L147) | Add an admin erase action that also covers raw rows, messages and logs |
| 5 | **No browser security headers** | Tested on `/login` | Set CSP, HSTS, `nosniff`, `frame-ancestors` and a referrer policy. Turn off `X-Powered-By` |
| 6 | **Staff sign-in is password only.** Sessions last 7 days, and a role change can take 5 minutes to apply | Read. [auth.ts](src/lib/auth.ts) | Add MFA for admins and stewards, and shorten sessions |
| 7 | **The deploy job would not ship new code.** Compose has no `image` for the app, and the script never updates the source on the server | Read. [ci.yml](.github/workflows/ci.yml) | Deploy the image CI already builds, by commit SHA |
| 8 | **Vulnerable dependency.** `npm audit` reports a high-severity issue in `unzipper`, used by `exceljs`. Whether uploads can reach it is not confirmed | Tested | Check whether it is reachable, then override or replace it. Add `npm audit` to CI |
| 9 | **Import has no size or row limit**, although analysis stops at 25 MB | Read. [run/route.ts](src/app/api/import/run/route.ts) | Share one limit across both routes and set it at the proxy |

### P2: when next in the area

| # | Gap | Simplest fix |
|---|---|---|
| 1 | No foreign keys between registry tables | Add them, after checking for orphan rows |
| 2 | N1 IDs come from `Math.random`, so they are not safe as secrets | Use `crypto.randomInt` |
| 3 | Two stewards could decide the same review at once | Update only where the status is still `open`, inside the transaction |
| 4 | Six unit tests, none covering permissions or matching directly | Start with P0 regressions, run against PGlite |
| 5 | `SMTP_FROM`, `GEMINI_FALLBACK_MODEL` and `NIRMAAN_HELPLINE` are not passed through Compose | Add them to [docker-compose.yml](docker-compose.yml) |
| 6 | Messages are sent one by one inside the web request | Use a PostgreSQL-backed queue once a gateway is connected |

## 10. Key decisions

| Decision | Reason | Cost accepted |
|---|---|---|
| Modular monolith | Small team, one product, simple to run | Parts cannot scale separately |
| One ingest path | One set of identity rules to trust | Changes to it need extra care |
| Matcher in TypeScript | No second runtime, and scores can be explained | We maintain the weights ourselves |
| Favour precision over recall | Merging two children is worse than keeping a duplicate | Stewards have a review queue |
| Match index in memory | Fast imports without extra infrastructure | One replica, and memory grows with the registry |
| Model picks from a catalog | No generated SQL, and answers can be checked | New questions need a catalog entry |

Weights are tuned on synthetic data. Measure them again on a labelled sample of real records before trusting automatic links.
