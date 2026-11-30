---
name: demo-mode
description: Use when adding a superadmin "demo mode" to a web app, a switch that serves the same UI and API from a separate, made-up, in-memory dataset so the product can be shown or used for training without exposing real data. Covers the in-memory store, per-request dispatch, session flag, stale-tab guard, seeding, UI and the tests to write.
---

# Demo mode (a separate in-memory world)

## What it is

A mode only a superadmin can turn on. In demo mode the app behaves exactly as usual, same UI,
same API, same business rules, but every read and write goes to a separate **in-memory** dataset
of made-up data, never to the real database. Typical uses:

- showing the product to people who must not see real data
- training new staff, who can click, create and approve anything without consequences

## Before you build

1. Read the codebase: how the HTTP server is constructed, how sessions and auth work, whether all
   storage sits behind one interface, and which features cause outbound side effects (email,
   webhooks, exports, imports).
2. Ask the user for the specifics, then fill in every `<…>` below:
   - how many demo tenants/units/orgs and their names (e.g. "Demo - Country1 … CountryN")
   - how their configurations differ (currency, policy settings, feature toggles, …)
   - which record kinds and workflow states must appear
3. Check deployment: this design assumes **one server process holds the demo world**. With several
   instances behind a load balancer, each would hold a different demo world, discuss sticky
   sessions or a shared/rebuildable demo store before designing.
4. Brainstorm, write a design doc, write a plan, then implement with TDD.

## Architecture

### 1. Storage seam (prerequisite)
All data access goes through one store interface with an in-memory implementation and the real
(DB) implementation. If the app has none, add it first. The in-memory store must pass the **same
contract test suite** as the DB store, so the demo behaves exactly like production.

### 2. The demo world
One in-memory store plus a **complete second server instance** built over it, from the same
constructor as the real server, with its own background jobs (sweepers, schedulers).

- Built once at boot and rebuilt on "reset".
- Lives only in memory: a restart wipes it and builds a fresh one. That is intended.
- Held in an atomic pointer, so a reset swaps the whole world at once.
- Building is fast (target < 2 s) and deterministic for a given "today".

### 3. Dispatcher
The top-level HTTP handler, in front of both servers.

- Always routed to the real server: login, logout, health check, and
  `/api/demo/enter|leave|reset`.
- Everything else: look up the caller's session in the **real** session store. If it has
  `demo = true` and the user is still a superadmin, route to the demo server; otherwise to the
  real one.
- The demo flag lives on the real session record. Add a `demo` field, `SetSessionDemo(id, bool)`
  and `ListDemoSessions(now)`. Entering demo mode does not log anyone out; the flag ends with the
  session. Session touch and expiry still run on the real store.

### 4. Mirroring the presenter
The demo store has no real users. On the first demo request, under a mutex, copy the user in:

- strip the password, memberships and personal settings
- force the superadmin role with all scope
- create the matching session with `demo = true`

This must be safe when a booting page fires many requests in parallel right after a restart or
reset. On reset: rebuild the world, then re-mirror every session `ListDemoSessions` returns.

### 5. Security rules (fail closed)
- Only a superadmin can enter, leave or reset; the three routes require the global wildcard
  capability.
- Role check finds a definite non-superadmin → clear the demo flag and serve real data with their
  normal permissions.
- Role check hits a store error → answer **503 from the demo side** and keep the flag. A store
  error must never route a demo session to real data.
- The demo world makes **no outbound side effects**: no emails, webhooks, exports to
  <payroll/ERP/…>, or file imports. Disable or stub them in the demo server and hide
  <import/integration pages> in the UI.
- The real audit log records demo mode only as `demo.entered`, `demo.left`, `demo.reset`.
  Everything done inside the demo is audited only in the demo store.

### 6. Stale-tab guard (critical)
A tab opened in one mode must never show data from, or write to, the other mode.

- Every response carries `X-Demo-Mode: 0|1`. Add it to CORS `Access-Control-Expose-Headers`.
- The client sends `X-Demo-Expect: <mode it booted in>` (add it to CORS `Allow-Headers`). If it
  doesn't match the caller's current mode, the server answers **409** without running the handler.
  A request without the header passes.
- Client: on a mismatched `X-Demo-Mode`, do a full page reload and return a promise that **never
  settles**, so no stale data is rendered. Ignore responses without the header.
- Per-browser storage (recently opened items, drafts, filters) is keyed per mode
  (`…demo.<userId>` vs `…<userId>`).

### 7. Seeding with the product's own logic
- Write through the store and the app's domain services (<pricing/calculation/validation>), never
  hard-coded totals: every number is one the product itself would compute.
- Build about 2 years of history year by year, applying approved changes the way the app applies
  them, with backdated decision times and audit entries.
- Made-up personas (CEO, HR lead, department heads, payroll, …) file and decide requests. They
  have **no password**, so nobody can sign in as them.
- Put work items in every state (<pending, approved, scheduled, rejected, withdrawn, …>) so every
  screen and badge shows something.
- Include deliberate edge cases: one record that can't be computed (to show the warning), a
  backdated exception, a future-dated scheduled change, a draft for next year, and units with
  different policies.
- All names are clearly fictional; emails use `@demo.example`.

## UI
- Header button "Demo mode", shown only to a superadmin not already in demo mode.
- In demo mode: a full-width red banner "Demo, made-up data. Nothing here is real." with
  "Reset demo" and "Leave demo". Not dismissible, `role=status`. On failure show an error and don't
  reload; on success do a full reload.
- Browser tab title prefixed with `[Demo]`.
- `/me` returns `demo: true|false`; the client auth store exposes it.
- i18n keys for every new string, in every locale the app ships.

## Tests (all must exist and pass)
- **Contract:** the session demo flag on both store implementations.
- **Seed:** unit configurations as specified; every record computes except the one intended gap;
  requests in every state and kind; history ≥ 2 years; deterministic (two builds give equal
  normalised output); build < 2 s.
- **Dispatcher:**
  - enter → served by demo; leave → served by real
  - a non-superadmin can't enter and is dropped out if demoted
  - stale tab both ways: 409 for a read and for a write, and no write reaches the real store
  - 16 parallel first requests after a world swap all return 200, repeated 10 times
  - role read error → 503 from the demo side, flag kept
  - reset re-mirrors active presenters
  - the real audit log contains only entered/left/reset
- Every new mutating route covered by the app's audit/route fixture tests, if it has them.
- **Client:** header guard (reload, never resolves, ignores a missing header, sends the expect
  header); banner buttons and error state; per-mode recent lists.

## Out of scope
Persisting demo data across restarts, demo mode for non-superadmins, separate demo deployments,
anonymising real data.

## Common mistakes
| Mistake | Consequence |
|---|---|
| Storing the demo flag in the demo store | Lost on restart/reset; the presenter silently lands in real data |
| Failing open on a role-check error | A database blip shows real data under the demo banner |
| Resolving a response from the other mode before reloading | A frame of real data renders in a demo tab (or vice versa) |
| Hard-coding seed amounts | Demo numbers disagree with what the product computes |
| Sharing background jobs or integrations with the real server | Demo actions send real emails or exports |
| Mirroring without a lock | Parallel first requests race and some fail |
