# Architecture

This page is a summary. The full design notes, with the reasoning behind each decision, are in
[ARCHITECTURE.md](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/ARCHITECTURE.md), and the code's
module docs (`//!`) carry the rest.

## The two jobs of the hub

gamehub does exactly two things: **vendor integrations** and **operator connectivity**. Operators
talk to one gRPC contract; vendors are reached through one adapter crate each; the hub holds no
money and moves it only by calling the operator's own wallet.

There are two products, and each partner row declares which one it supplies (`partners.type`):

| | Casino | Sportsbook |
|---|---|---|
| Catalog | games and providers, synced by the `sync` job | none: the storefront belongs to the vendor |
| Launch | a URL to send the player to | a data set the frontend uses to boot the vendor's SDK |
| Routing | provider -> partners per operator, by priority, chosen per game | one partner per operator (`sportbook_connects`) |
| Settlement | within the session, seconds | hours later, after the session is gone, found by the vendor's bet id |
| Callbacks | one at a time | settlements and rollbacks in batches, outcome per item |
| Operator wallet calls | `Balance`, `PlaceSpin`, `SettleSpin`, `RollbackSpin`, `CloseRound` | `Balance`, `Bet`, `Win`, `RollbackBet` |

## Components

```mermaid
flowchart LR
    OP[Operator backend] -- "gRPC :9090<br/>GatewayService" --> API
    ADM[Catalog editor] -- "gRPC :9090<br/>GameService / ProviderService" --> API
    V[Game vendor] -- "HTTP :8080<br/>/webhook/{partner}" --> API

    subgraph hub [gamehub server]
        API[api] --> ENG[engine]
        API --> REG[partners registry]
        ENG --> REG
        REG --> P1[vendor crates]
    end

    P1 -- "launch, catalog, grants<br/>HTTPS" --> V
    ENG --> PG[(PostgreSQL)]
    ENG --> RD[(Redis)]
    ENG --> S3[(S3 bucket)]
    ENG -- "gRPC<br/>WebhookService" --> W[Operator wallet]
    CUR[currency.v1 service] -. "unit scale<br/>(optional)" .-> hub

    SYNC[sync job] --> P1
    SYNC --> PG
    RTP[rtp job] --> PG
    MIG[migrate job] --> PG
```

| Crate | Role |
|---|---|
| `core` | Shared types: money (signed nano), identity slugs, error codes, logging, metric names. |
| `partner-sdk` | The `Partner` and `SportbookPartner` traits, the canonical callback types, `PartnerConfig`, and the `kit` (HTTP client, HMAC/JWT helpers, money conversion). |
| `partners/*` | One crate per vendor protocol. A vendor crate depends only on `partner-sdk` and `core`, so it cannot reach the database. |
| `partners/registry` | The only place partner crates are listed, one Cargo feature each. Indexes them by `integration()`. |
| `engine` | Use cases: routing, sessions, the spin pipeline, sportsbook, freespins, catalog sync, catalog images, the launch proxy. |
| `api` | `GatewayService`, `GameService`, `ProviderService`, and the HTTP webhook router. Translation only. |
| `store` | Postgres via sqlx, one module per table, embedded migrations. |
| `cache` | Redis: sessions, wallet locks, nonces, rollback markers. |
| `wallet` | Client of the operator's `WebhookService`. |
| `currency` | Client of the optional `currency.v1` service (unit scale only). |
| `storage` | S3 PUT for catalog images (SigV4, no AWS SDK). |
| `app` | The binaries: `gamehub` (server), `migrate`, `sync`, `rtp`. |

The server and the jobs are separate processes: the server answers in milliseconds, while a sync
pulls tens of thousands of rows and the RTP recalculation aggregates a day of spins. Separate
processes do not share a connection pool, and a failed job does not take the server down.

## Request flows

### Real-money launch (`LaunchCasino`)

1. `api` authenticates the operator by `x-operator-id` / `x-operator-key` (constant-time compare,
   operator row cached for 5 seconds).
2. If `freespin_id` is given, the grant is resolved by the operator's reference first, then by the
   hub's id, and must belong to this operator. A grant can only be played at the partner that
   issued it.
3. Otherwise `engine` resolves the route: the game's provider must be routed for this operator to a
   partner that carries the game; the most preferred such partner wins (route priority, then
   partner priority, then identity). No such partner gives `NO_ROUTE`.
4. A random session token is written to Redis **before** the vendor is called (some vendors ask
   for the balance before they return the URL). Sessions live 24 hours, extended on use.
5. The partner crate calls the vendor with the token, the player named as
   `<operator>-<player_id>`, and the game's symbol at that partner. If the vendor mints its own
   session id, it is stored as a second key for the same session.
6. The URL is returned, rewritten through the launch proxy when configured.

No round is opened by a launch: a round is created by its first money leg.

### Spin callback to the wallet

```mermaid
sequenceDiagram
    participant V as Vendor
    participant H as gamehub
    participant R as Redis
    participant P as Postgres
    participant W as Operator wallet
    V->>H: POST /webhook/{partner} (bet + win)
    H->>H: partner row, IP allowlist, signature
    H->>R: claim nonce (if the scheme has one)
    H->>R: session by token (fallback: round row)
    H->>R: lock wallet (operator + player + currency)
    H->>R: rollback marker? (refuse if already rolled back)
    H->>P: open round, insert legs (UNIQUE round_id, external_id)
    H->>W: SettleSpin (win first)
    W-->>H: id, balance
    H->>W: PlaceSpin (then bet)
    W-->>H: id, balance
    H->>P: store operator_tx
    H->>R: unlock
    H-->>V: balance, in the vendor's format
```

1. The partner is found by the path segment `{partner}`, which is the partner **row** identity,
   not the protocol: two accounts of one vendor have two addresses and two sets of keys.
2. `allowIps` is checked, then the partner crate verifies the signature and parses the call into
   the canonical form: balance, money (bet and/or win), rollback, or a vendor-issued grant.
3. A nonce, if the vendor sends one, is claimed before any side effect.
4. The session is found by the token or the vendor's session id. If it has expired, the hub can
   recover it from the round row; some vendors address the player directly (`<operator>-<player>`)
   or name a free-round grant instead of a session.
5. Under the player's wallet lock, each leg is inserted with a key derived from the vendor
   transaction (`:place`, `:settle`), wins before bets. A retry hits the unique index and gets the
   original answer; a leg the operator never confirmed is retried under the same key.
6. Each leg becomes a `SettleSpin` or `PlaceSpin` on the operator's wallet. If one leg is refused,
   the legs this call already booked are reversed, so the call applies entirely or not at all.
7. `CloseRound` is called when the vendor marks the end of the round.
8. The partner crate renders the answer in the vendor's own format and codes.

A definite refusal (insufficient funds, limit, blocked player) and an unknown outcome (timeout,
transport error) are kept apart all the way to the vendor's response, because some vendors start a
rollback loop on "unknown".

### Rollback

1. A rollback names the original vendor transactions.
2. A rollback marker is written to Redis (25 hours) **before** anything is reversed, so a
   transaction that arrives after its own rollback is refused.
3. Each leg is reversed with a compensating row of its own (`:rollback`), win before bet, and the
   operator receives `RollbackSpin` with the `id` of the leg being cancelled.
4. A leg the operator never confirmed is not reversed at the operator. Rolling back a leg of a
   closed round reopens the round.

### Sportsbook settlement

1. `OpenSportbook` stores a session and returns SDK data; without a player it returns guest data
   and opens no session.
2. The vendor exchanges the public token for a private one (single use), then places stakes
   (`Bet` on the wallet) by session and confirms each with its bet id.
3. Settlements arrive hours later in batches and find each bet by the vendor's bet id. Each item is
   applied on its own: one item that fails does not fail the others.
4. A payout of zero or more is a `Win`; a negative settlement (resettlement of a paid bet) is a
   `Bet` that takes what the balance holds and reports the rest to the vendor as debt.
5. Batched rollbacks become `RollbackBet` per leg.

## Data model

| Table | Holds |
|---|---|
| `operators` | identity, shared secret, wallet `webhook_url`, enable |
| `partners` | identity, integration, type (`CASINO`/`SPORTBOOK`), config JSONB, priority, is_proxy, enable |
| `casino_providers` | provider identity, name, images (paths), aliases, tags |
| `casino_games` | game identity, name, provider, images (paths), tags, locales, platforms, play lines, RTP |
| `casino_partner_game_connects` | a game at a partner: the vendor symbol (`external_id`) and the demo/freespin/bonus-buy/jackpot flags |
| `casino_provider_connects` | routes: (provider, operator, partner) with optional priority and enable |
| `casino_rounds` | one row per round: player, game, partner, operator, currency, grant, vendor round id, `end_at` |
| `casino_spins` | money legs (`BET`, `WIN`, `ROLLBACK`), signed nano amount, `operator_tx`; `UNIQUE (round_id, external_id)` is the idempotency key |
| `freespins` | free-round grants: game, operator, partner, player, amount, count, currency, presets, operator reference, `external` flag |
| `sportbook_connects` | the one sportsbook partner of an operator |
| `sportbook_bets` | a sports bet: vendor transaction, vendor bet id, player, currency |
| `sportbook_bet_transactions` | bet legs with `operator_tx` and resettlement `debt` |

Money is `BIGINT` nano everywhere; times are `TIMESTAMPTZ` UTC. Redis holds only what lives as long
as a session: tokens, vendor session ids, locks, nonces, rollback markers. Losing Redis breaks open
sessions; it does not touch a booked leg.

The schema is in [migrations/](https://github.com/nekzabirov/Casino-Game-Aggregator/tree/main/migrations).

## What is deliberately not here

- An admin API: operators, partners and routes are edited with SQL.
- Configuration in code: credentials live in `partners.config`, platform secrets in the
  deployment's secret store.
- Lobbies, collections, jackpots and bonuses: those belong to the operator's platform.

The only catalog edit over gRPC is game and provider images (`GameService`, `ProviderService`).
