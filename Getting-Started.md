# Getting Started

This page brings up the whole stack on one machine, registers an operator and a partner with SQL,
calls the gRPC API with `grpcurl`, and points the hub at a fake operator wallet so that money
callbacks have somewhere to go.

## Prerequisites

- Docker with the Compose plugin.
- [`grpcurl`](https://github.com/fullstorydev/grpcurl) to call the gRPC API.
- `psql`, or use the one inside the Postgres container.
- For the fake wallet: Rust (the toolchain is pinned in `rust-toolchain.toml`) and `protoc` on
  `PATH`. See [Development](Development).

## Start the stack

From the repository root:

```bash
docker compose up --build
```

The image is built once and shared by every service that runs a hub binary
([docker-compose.yml](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/docker-compose.yml)):

| Service | What it does |
|---|---|
| `postgres` | PostgreSQL 16 (user, password and database are all `gamehub`). Holds the catalog and the money legs. Data lives in the `pgdata` volume. |
| `redis` | Redis 7 with persistence switched off. Holds sessions, wallet locks, nonces and rollback markers - nothing that must survive a restart. |
| `migrate` | Runs the `migrate` binary once and exits. Every hub service waits for it to finish successfully. |
| `gamehub` | The server: operator gRPC on port 9090 and vendor webhooks over HTTP on port 8080 inside the network. |
| `cron` | Runs `sync` immediately, then every 7 days (`SYNC_INTERVAL_SECONDS=604800`, a variable of the compose loop, not of the binary). |
| `rtp` | Sleeps 24 hours, then runs `rtp` with `RTP_WINDOW_HOURS=24`, in a loop. |
| `sync` | A one-off catalog sync. It is in the `manual` profile, so `up` does not start it; run it with `docker compose run --rm sync`. |

Ports published on the host:

| Host port | Container port | What |
|---|---|---|
| `59090` | `gamehub:9090` | operator gRPC (plaintext HTTP/2) |
| `58080` | `gamehub:8080` | vendor webhooks HTTP, health check |
| `55432` | `postgres:5432` | PostgreSQL |
| `56379` | `redis:6379` | Redis |

The metrics port (9464) is not published by compose. See [Deployment](Deployment) for metrics.

Check that the server is up:

```bash
curl http://localhost:58080/__health
# ok
```

The compose file leaves the `S3_*` variables empty, so the server starts without image storage and
`UpdateImage` answers `UNAVAILABLE`. Everything else works. See [Configuration](Configuration).

## Register an operator

There is no admin API: operators, partners and routes are rows in Postgres. Open a shell:

```bash
docker compose exec postgres psql -U gamehub gamehub
# or, from the host:
psql postgres://gamehub:gamehub@localhost:55432/gamehub
```

An operator is an identity, a shared secret and the address of its wallet:

```sql
INSERT INTO operators (identity, secret, webhook_url)
VALUES ('demo_operator', 'seKret-1', 'http://wallet-host:59092');
```

- `identity` and `secret` are what the operator sends in `x-operator-id` / `x-operator-key`, and
  what the hub sends back when it calls the operator's wallet.
- Do not put a dash in `identity`. The hub names a player to vendors as `<operator>-<player_id>`
  and splits that value at the first dash to find the operator again.
- `webhook_url` is a full URI with a scheme. `https://` turns on TLS for the wallet client;
  `http://` is plaintext. The value above points at the fake wallet described below.

Changes to `operators` and `partners` reach a running server within 5 seconds (the in-process
directory cache), without a restart.

## Register a partner

A partner row names a vendor account: `integration` picks the code that speaks the protocol, and
`config` holds the credentials. Every integration reads its own keys; the full list is on
[Configuration](Configuration#partner-configuration). Example for a OneGameHub account (the
values are placeholders, use the ones the vendor issued):

```sql
INSERT INTO partners (identity, integration, name, type, config)
VALUES (
  'onegamehub',
  'ONEGAMEHUB',
  'OneGameHub',
  'CASINO',
  '{"gateway": "api.example.com", "partner": "your-partner-id", "secret": "your-secret"}'
);
```

- `identity` is the row's name and also the vendor's callback address:
  `https://<your-hub-host>/webhook/<identity>`. Give the vendor that URL.
- `integration` must match a compiled-in integration exactly (for example `ONEGAMEHUB`,
  `GAMINGFLOW`, `01TECHSPORT`); the full list is on [Providers](Providers). The server logs the
  compiled-in casino integrations at startup, in the `startup` log line.
- `type` is `CASINO` (the default) or `SPORTBOOK`.
- `priority` (default `100`, lower wins) decides which partner serves a provider when several
  carry it. See [Catalog Sync](Catalog-Sync).

## Load the catalog

With real vendor credentials in `config`, pull the catalog:

```bash
docker compose run --rm sync                      # every enabled casino partner
docker compose run --rm -e PARTNER=onegamehub sync # only this partner row
```

The sync writes providers, games and partner links, then creates a provider route for every
enabled operator, so the games become visible to `demo_operator` without further SQL.

Without vendor credentials you can still see the API work by inserting a tiny catalog by hand:

```sql
INSERT INTO casino_providers (identity, name) VALUES ('demo_studio', 'Demo Studio');

INSERT INTO casino_games (identity, name, provider_identity)
VALUES ('demo_studio_book_of_tests', 'Book of Tests', 'demo_studio');

-- the game's symbol at this partner, and what the partner can do with it
INSERT INTO casino_partner_game_connects
       (partner_identity, game_identity, external_id, demo_enable, freespin_enable)
VALUES ('onegamehub', 'demo_studio_book_of_tests', 'book-of-tests', TRUE, TRUE);

-- the route: at this operator, this provider is served by this partner
INSERT INTO casino_provider_connects (provider_identity, operator_identity, partner_identity)
VALUES ('demo_studio', 'demo_operator', 'onegamehub');
```

A game is visible to an operator only when all four rows exist and are enabled. A launch of such a
game still goes to the vendor, so it only succeeds with a real account.

## Call the API

The server does not enable gRPC reflection, so give `grpcurl` the proto files. Run from the
repository root:

```bash
grpcurl -plaintext \
  -import-path proto -proto gamehub/v1/gateway.proto \
  -H 'x-operator-id: demo_operator' -H 'x-operator-key: seKret-1' \
  -H 'x-request-id: try-1' \
  localhost:59090 gamehub.v1.GatewayService/ListCasino
```

Launch a game for a player (the hub stores no players; `player_id` is the operator's own id):

```bash
grpcurl -plaintext \
  -import-path proto -proto gamehub/v1/gateway.proto \
  -H 'x-operator-id: demo_operator' -H 'x-operator-key: seKret-1' \
  -d '{"game": "demo_studio_book_of_tests", "player_id": "42", "currency": "EUR",
       "locale": "en", "lobby_url": "https://casino.example.com/lobby",
       "platform": "PLATFORM_DESKTOP"}' \
  localhost:59090 gamehub.v1.GatewayService/LaunchCasino
```

The answer is `{"url": "..."}` - the address to send the player to. A refusal carries the reason in
the `x-error-code` trailer; `grpcurl -v` prints it. See [API](API#errors).

## Run the fake operator wallet

[`crates/app/examples/fake_operator.rs`](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/app/examples/fake_operator.rs)
is a test double of an operator: it implements `WebhookService`, checks the
`x-operator-id` / `x-operator-key` pair, keeps balances in memory (every player starts with 100
units of the default scale), is idempotent by the leg `id` and refuses with `x-error-code`.

```bash
ADDR=0.0.0.0:59092 OPERATOR_ID=demo_operator OPERATOR_SECRET=seKret-1 \
  cargo run -p gamehub --example fake_operator
```

| Variable | Default | Meaning |
|---|---|---|
| `ADDR` | `127.0.0.1:59092` | listen address |
| `OPERATOR_ID` | `demo_operator` | the identity the hub must present |
| `OPERATOR_SECRET` | `seKret-1` | the secret the hub must present |

The compose server runs in a container, so it must reach the wallet on your machine. That is why
the example binds `0.0.0.0` and the operator row above uses `http://wallet-host:59092`: give the
`gamehub` container that name with Docker's `host-gateway` alias in a local override file next to
`docker-compose.yml` (Compose picks it up automatically):

```yaml
# docker-compose.override.yml
services:
  gamehub:
    extra_hosts:
      - "wallet-host:host-gateway"
```

Then `docker compose up -d gamehub` to recreate the container.

Alternatively, run the server itself on the host and point `webhook_url` at
`http://127.0.0.1:59092`:

```bash
docker compose up -d postgres redis migrate
DATABASE_URL=postgres://gamehub:gamehub@localhost:55432/gamehub \
REDIS_URL=redis://localhost:56379 \
cargo run -p gamehub --bin gamehub
```

Run `docker compose stop gamehub` first if the compose server is up. The host-run server listens on
the default ports, so call gRPC on `localhost:9090` and webhooks on `localhost:8080`.

Each wallet call is printed by the fake operator (`place`, `settle`, `rollback`, `close`, `bet`,
`win`), which makes it easy to follow a vendor callback through the hub.

## Next steps

- [Configuration](Configuration) - every variable and every partner config key.
- [Operator Integration](Operator-Integration) - the contract a real operator implements.
- [Catalog Sync](Catalog-Sync) - how games, providers and routes are built.
