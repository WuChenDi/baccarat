# Baccarat on Telegram

A multi-room baccarat table that lives inside Telegram groups: the bot opens rounds and
narrates them in the chat, a Mini App handles betting and the bead/road display, and an
operations console manages limits, balances, ledgers and audit trails.

Everything runs on **one Cloudflare Worker** — Durable Objects hold live rounds, D1 holds
the books, and the three front-end surfaces (marketing site, Mini App, console) are one
pre-rendered Nuxt build served by the Worker's asset binding. A single deploy ships all
of it.

**▶ Live: [bac.cdlab.workers.dev](https://bac.cdlab.workers.dev/)** — the landing site.
The Mini App at `/webapp` only authenticates when opened from inside Telegram, and
`/dashboard` needs operator credentials.

![Operations console, landing site and the Mini App betting view with road maps](https://cdn.jsdelivr.net/gh/cdLab996/picture-lib/wudi/baccarat/og-image.png)

> **About this repository.** This is the public write-up. The implementation lives in a
> private repository; what follows is the system design, the constraints that shaped it,
> and the properties it is built to hold — enough to evaluate or rebuild the architecture,
> not a code drop.

---

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Why this shape: two Telegram constraints](#why-this-shape-two-telegram-constraints)
- [Four trust boundaries in one Worker](#four-trust-boundaries-in-one-worker)
- [Game and money model](#game-and-money-model)
- [Fairness: release a card, never supply one](#fairness-release-a-card-never-supply-one)
- [What the live feed does and does not reveal](#what-the-live-feed-does-and-does-not-reveal)
- [Bot commands](#bot-commands)
- [Operations console](#operations-console)
- [Data model and configuration](#data-model-and-configuration)
- [Operating it](#operating-it)
- [Known limits and deliberate omissions](#known-limits-and-deliberate-omissions)
- [Tech stack](#tech-stack)

---

## What it does

| Surface | Who uses it | What it is |
|---|---|---|
| **Group bot** | Players in a Telegram group | Opens rounds, takes `/bet`, rolls the cards as Telegram dice, narrates every state change |
| **Mini App** | Players | Chip-based betting, live totals over WebSocket, road maps, per-round history |
| **Console** | Operators | Tables, bet limits, timing knobs, player balances, rounds, audit log, reconciliation |

One deployment serves **any number of groups**. A room is keyed by Telegram chat id, and
each room is one Durable Object instance — the group *is* the room key.

## Architecture

```
Telegram group
   │  /newgame /bet /deal …          ┌──────────────────────────────────────┐
   ├──── webhook (secret token) ───► │  Worker (Hono + grammY)              │
   │                                 │    /webhook   /api/*   /admin/*      │
   │  ◄──── round messages / dice ── └──────┬───────────────────────┬───────┘
   │                                        │                       │
   │  pinned "enter the table" message      │ one chat id           │ static assets
   │  t.me/<bot>/<app>?startapp=<chatId>    │ one room              │
   ▼                                        ▼                       ▼
Mini App ── initData signature ─────► BaccaratGameRoom (DO)   /webapp/*  /dashboard/*
   ▲        + group membership check       │  state machine · alarms · WS fanout
   └──────── WebSocket frames ─────────────┤
                                           ▼
Console ── bearer token ──► /admin/*  ───► D1 (Drizzle)
                                      users · accounts · ledger · tables · limits
                                      games · bets · settlements · audit log
```

Two Durable Object classes:

| Class | Granularity | Holds |
|---|---|---|
| `BaccaratGameRoom` | one per chat id | The live round: state machine, persisted schedule entries, alarms, WebSocket fanout |
| `LoginGuard` | one per console client | Failed-login counters and lockout for that client |

Round state advances `betting → locked → revealing → settling → finished`. Every wait in
that sequence is fenced by its own persisted schedule entry and its own alarm, written
*before* the wait is announced — so a round can never park mid-reveal with bets debited
and no alarm armed.

## Why this shape: two Telegram constraints

The entry flow looks unusual because the platform forces it:

1. **Inline `web_app` buttons are rejected outside private chats** (`BUTTON_TYPE_INVALID`).
   The group entry point therefore has to be an ordinary URL button pointing at the Mini
   App's direct link.
2. **`initData` from a group carries no `chat.id`** — only `user`, `chat_type`,
   `chat_instance`. The room key has to travel through `startapp`, and the client reads it
   back from `initDataUnsafe.start_param`.

Because the chat id arrives as client input, it is never trusted on its own: every Mini
App request re-verifies with Telegram that the authenticated caller is actually a member
of the group they claim.

## Four trust boundaries in one Worker

Four authentication models coexist. Any route change starts with identifying which one it
belongs to.

| Route group | Caller | Authentication | On failure |
|---|---|---|---|
| `/webhook` | Telegram | `X-Telegram-Bot-Api-Secret-Token` compared against the configured webhook secret, rejected before dispatch | 503 if the secret is unset — the bot goes deaf rather than open |
| `/api/*` | Mini App | `initData` signature verification **plus** a live group-membership check | 401 / 403 |
| `/admin/*` | Console | Password login issues a bearer session token; every other route is guarded | 401, without disclosing which credential is missing |
| Legacy root routes | Scripts / operators | Shared API key header | 401, audited |

**Every secret fails closed.** Leaving one unset does not open a door, it removes a
capability: no bot token means the Mini App can authenticate nobody; no API secret means
every admin request is rejected *and* the console cannot even sign a session token; no
webhook secret means updates are refused; no admin password means the console is off. An
optional chat-id allowlist scopes which groups a deployment serves at all — empty means
all groups.

Session tokens carry a fingerprint of the admin password at issue time and are re-checked
per request, so **rotating the password immediately ends every live session**. That is
intentional — there is no session store to revoke against — but it means rotating
mid-shift kicks people out.

Failed logins are counted per client IP by `LoginGuard` (5 failures in 15 minutes → 15
minute lockout). Per-client rather than global, because a global counter is a
denial-of-service switch.

## Game and money model

| Dimension | Rule |
|---|---|
| Bet types | Banker, Player, Tie, Banker Pair, Player Pair |
| Default odds | 1:1 banker/player, 1:8 tie, 1:11 pairs. Stored in basis points; a table's own value wins, otherwise the global default is inherited |
| Currencies | Two parallel accounts (a settlement currency and a promotional one) that **never convert** into each other. There is no exchange rate anywhere |
| Amounts | Integer micro-units throughout (1 unit = 1,000,000), matching on-chain USDT precision. Decimals exist only in the render layer |
| Ledger | Append-only, entries tagged `bet` / `payout` / `refund` / `grant` / `adjust` |
| Limits | Per bet type, stored as rules rather than table columns; per-tier per-round caps stored separately |
| Chip denominations | An operator setting, not a build-time constant |
| Reconciliation | Two layers: aggregate balances against ledger sums, plus a per-wallet walk asserting `balance_after` continuity |

Money never depends on floating point, and no code path converts between the two
currencies — an invariant that is much cheaper to hold than to restore later.

## Fairness: release a card, never supply one

Rounds can be dealt by the bot, by the designated player, or automatically. When a player
deals, the button **releases** a card; it never **supplies** one.

- The request body carries nothing the outcome depends on. The two fields it may carry —
  which side and which card index — are the caller's *belief* about which card they are
  releasing; they are compared against the wait the round is actually parked on, and can
  only ever cause a rejection. That is what stops a stale button from firing the next card.
- Any field a client might invent for a value — `card`, `value`, `dice` — is read by
  nothing. The route does not forward it, the room does not pass it, and the engine
  function has no parameter that could receive it.
- The server replays the same reveal step every card in the engine has always used: a
  Telegram dice roll, with a rejection-sampling CSPRNG draw as the fallback when the dice
  API fails. **Player-released and bot-rolled cards come from the same code.** The only
  difference is who decided *when*.

This is enforced by absence rather than validation, and the reason matters: by reveal
time every bet is already debited and the payout is a pure function of six cards, so a
client-chosen number is a client-chosen payout. No range check or signature over a
client-supplied value can recover fairness, because the value is still chosen by the party
who profits from it.

Timeouts are covered: if the designated dealer never presses, the bot rolls the card and
the round continues.

## What the live feed does and does not reveal

Bets are broadcast as they land, which is why clients can fold in new totals without
waiting for the betting window to lock. A consequence was reviewed and accepted: an
observer keeping consecutive frames can difference them to recover individual stake
*amounts*.

What the feed never carries is **who** placed them. No frame on any emission path — live
frames, per-socket frames, the WebSocket opening frame, sync replies — carries a user id,
a username, or a per-person amount, and the aggregate the bot posts to the group names no
Mini App bettor either. Attributing a recovered amount to a person requires a side channel
the feed does not provide.

One frame field is self-referential by design: a connection is told whether *it* is the
top bettor on a side (`player`, `banker`, `both`, or none). Who holds the other side stays
on the server. The cost is that frames are serialised per socket instead of once per room;
the alternative shape — publishing the top bettors' user ids, as a reference
implementation did — is exactly the identity leak the rule exists to prevent.

The tie-break rule for "top bettor" is expressed in exactly one function, reused by both
the live path and the rebuild-from-database path, so a reconnecting client cannot get a
different answer from a live one.

## Bot commands

| Command | Effect | Who |
|---|---|---|
| `/start` | Posts the entry message with the table button (operators pin it) | Everyone |
| `/bet <type> <amount>` | Place a bet — `banker`, `player`, `tie`, `bankerPair`, `playerPair` | Everyone |
| `/deal` | Reveal a card as this round's designated dealer | Everyone |
| `/status` `/history` `/gameinfo <id>` `/id` `/help` | Queries | Everyone |
| `/newgame` | Open a new round | Group admins |
| `/process` | Settle the current round now | Group admins |
| `/stopgame` | Stop the round and refund its bets | Group admins |
| `/dealmode bot\|self\|user` | Choose who reveals cards | Group admins |
| `/autogame` `/stopauto` | Toggle automatic round opening | Group admins |

Privilege checks fail closed: private chats are refused, anonymous admins posting as the
group are refused, and if Telegram cannot be asked, the command is refused.

**Every round-changing action announces on both channels — the group message and the
socket frame — exactly once, from the engine that performs it.** The engine is the sole
writer of round state and already talks to both channels. Both failure modes have happened
in practice: a handler that also announces makes one channel speak twice, and a handler
that announces *instead* makes the other channel go silent. Command replies therefore stay
personal ("you staked X, you have Y left") and round aggregates belong to the engine.

## Operations console

Eight pages plus a login screen: overview, tables, bet limits, timing (chip denominations
live here too), players with balance adjustment, rounds, audit log, and reconciliation.
It is part of the same build and the same origin as the game, and ships in the same deploy.

**The audit trail makes two different promises, and the difference is inherent:**

| Class | When | Guarantee |
|---|---|---|
| Same-transaction | The effect is this Worker's own write (config change, ban, balance adjustment) — the audit statement rides in the same batch | The row exists if and only if the effect committed |
| Best-effort | The effect is remote (a command forwarded to a Durable Object, a Telegram message, a webhook registration) — written after the remote side already acted | The effect may have happened without a row |

Remote side effects cannot be rolled back, so failing the request because the audit write
failed would report a failure that did not happen and invite a retry that repeats the
effect. Persisting the row first is no better: it would assert an effect the remote call
can still refuse. Without a shared transaction, no ordering buys an "if and only if".

The practical consequence for a reader of the log: **for a forwarded action, a missing row
does not prove the action did not happen** — for a same-transaction action, it does. The
class is a property of the action, not of the row, so it is derived in one place and
emitted per row by the read API rather than stored as a column that could drift.

## Data model and configuration

Twelve D1 tables: users, accounts, ledger, tables, global config, runtime config, limit
rules, tier round limits, games, bets, game settlements, admin audit log.

**There are no environment variables beyond the secrets.** Everything an operator changes
is a D1 row read at request time — timing knobs in runtime config, the Mini App entry link
in global config. **No configuration change requires a redeploy.** Changing the bot or the
app short name is a form submission, not a release.

Bootstrapping is deliberately two steps that do different things:

- **Migrations create tables.** Applying only these leaves twelve empty tables; the bot
  throws every round and the console cannot rescue it, because config routes edit existing
  rows and 404 when the row is absent.
- **Seeding inserts four deployment-level configuration rows.** No users, no accounts, no
  tables — a table row is created the first time a group opens a round.

Seeding is idempotent (`INSERT OR IGNORE`), so re-running never overwrites operator edits
— but it *does* restore rows an operator deliberately deleted. It is a one-time opening
move, not a per-deploy step.

## Operating it

Three things that are cheap to know and expensive to learn:

- **Deploy when no round is running.** A round in flight at deploy time holds persisted
  state strings from the previous release; if a rename lands, recovery hands that round to
  the watchdog. Bets are still settled or refunded — what is lost is the round, not the
  money. Deployment is therefore manually triggered on purpose: pushing to the default
  branch does not ship.
- **Both migration histories are append-only ledgers.** D1 migrations and Durable Object
  migration tags are never edited, renumbered, or reordered once deployed — an edited entry
  desynchronises from what Cloudflare has already applied. A new class is a new tag.
- **A schema-drift gate runs in CI**, alongside lint, typecheck, a build, the test gate, a
  dry-run Worker bundle, and a from-scratch seed of a fresh database.

One CI detail worth copying: the test gate does not trust exit codes. A workspace filter
returns success for a package that has no test script at all, so the gate additionally
asserts that each package's test-runner summary line actually appeared — otherwise a
package that lost its test script sails through looking green.

A caveat for anyone writing the next table-rebuilding migration: the generator emits
`PRAGMA foreign_keys=OFF` at the top of the file but re-enables it after the *first*
rebuild, so every later `DROP TABLE` runs with constraints on. It passes on an empty
database and fails on one with data — and every local gate runs against an empty database.
Move the re-enable to the end of the file, and validate against a copy with data after
first proving enforcement was actually on.

## Known limits and deliberate omissions

Documented rather than hidden, so a reader can tell a judgement from an oversight.

- **A long enough database outage during settlement can strand a round.** Settlement
  retries on an alarm-driven schedule entry; when retries are exhausted the round has
  already been discarded locally and nothing holds the row id any more, leaving bets
  debited with neither payout nor refund. Recovery is enumerable rather than forensic —
  settlement is idempotent, so a round missed months ago is still recoverable. The right
  fix is bounded-but-longer backoff plus a signal an operator can see, not silent
  surrender.
- **A group that has never played looks like a broken one.** The table row is created by
  the group's first round, and until then every chat-keyed Mini App route returns 404. The
  API is behaving correctly — allowlist passed, membership passed, no table found — but the
  client cannot distinguish "not opened yet" from "request failed". The fix is to make
  emptiness expressible, not to pre-create rows: creating a table for any chat id that asks
  would cancel out the membership check.
- **A membership check that cannot reach Telegram is reported as 403, not 503.** Failing
  closed is correct and must not be "fixed" by letting callers through; only the label is
  wrong. Operators are told to read the response body rather than the status.
- **Persist-then-announce holds on the socket path but not on Telegram**, because rolling
  the dice and announcing the result are the same call. Closing it would put a persistence
  write inside the visible reveal latency and change the rhythm in the group — accepted as
  a trade-off rather than tracked as a defect.
- **No commit-reveal verifiable fairness.** The dice fallback is cryptographic and recorded
  on the round, but a player still cannot independently verify a round after the fact.
- **The game engine is not split.** It carries the state machine, the schedule queue,
  persistence, message copy, socket publishing, settlement retries, dealer arbitration and
  auto-start. Pure state transitions cannot be unit-tested without a database behind them.
  A structural problem with no defect behind it.

## Tech stack

| Layer | Choice |
|---|---|
| Runtime | Cloudflare Workers |
| HTTP | Hono |
| Telegram | grammY |
| Live state | Durable Objects (alarms, WebSocket hibernation-friendly fanout) |
| Storage | Cloudflare D1 with Drizzle ORM |
| Front end | Nuxt 4, pre-rendered; Pinia; three routes off one build |
| Validation | Shared zod schemas across Worker and client |
| Tooling | pnpm workspaces, Turborepo, Biome, Vitest with Miniflare-backed D1 for database tests |

Tests run arithmetic directly in Node and anything touching storage against a real D1
instance under Miniflare.
