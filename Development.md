# Development

> **Documentation rule.** Every change that affects behaviour, configuration, API, build or deployment MUST
> update `README.md` and the relevant pages in `docs/wiki/` in the same commit / pull request. A change is not
> done until the docs match the code.

The wiki is generated from `docs/wiki/` in the repository, so a documentation change goes through
the same pull request as the code it describes.

## Toolchain

- **Rust 1.88**, pinned in
  [rust-toolchain.toml](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/rust-toolchain.toml)
  together with `rustfmt` and `clippy`. `rustup` installs it on first use. Edition 2021.
- **`protoc`** on `PATH`. The `currency` and `wallet` crates compile their protos with the system
  `protoc` in their `build.rs`; the `api` crate uses a bundled one from `protoc-bin-vendored`
  (it needs `google/protobuf/struct.proto`). Install it with `apt-get install protobuf-compiler`
  on Debian/Ubuntu or `brew install protobuf` on macOS.
- **Docker** with the Compose plugin, for the local stack and the live tests.

## Build and check

```bash
cargo build --workspace --locked
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --locked
```

These are the checks CI runs
([.github/workflows/ci.yml](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/.github/workflows/ci.yml)),
plus `docker compose config --quiet` and a full `docker build`. Clippy warnings fail the build.

Run single binaries against the local stack:

```bash
docker compose up -d postgres redis
export DATABASE_URL=postgres://gamehub:gamehub@localhost:55432/gamehub
export REDIS_URL=redis://localhost:56379
cargo run -p gamehub --bin migrate
cargo run -p gamehub --bin gamehub
PARTNER=onegamehub cargo run -p gamehub --bin sync
cargo run -p gamehub --bin rtp
cargo run -p gamehub --example fake_operator
```

## Tests

- **Unit tests** live next to the code in `#[cfg(test)] mod tests` and need no services. Each
  partner crate tests its own parsing, signatures and answers on the vendor's fixtures; the
  registry checks that integrations are unique and that the sportsbook does not leak into the
  casino map.
- **Live tests** need a real Postgres or Redis. They live in `tests/live.rs` of the `store` and
  `cache` crates and are marked `#[ignore]`, so `cargo test` skips them. Run them against the
  local stack, after migrating:

```bash
docker compose up -d postgres redis
DATABASE_URL=postgres://gamehub:gamehub@localhost:55432/gamehub cargo run -p gamehub --bin migrate

DATABASE_URL=postgres://gamehub:gamehub@localhost:55432/gamehub \
REDIS_URL=redis://localhost:56379 \
cargo test -p gamehub-store -p gamehub-cache -- --ignored
```

The live store tests create rows under unique names and clean up after themselves.

Money paths (wallet calls, idempotency, rollbacks) need tests that pin the exact behaviour.

## Migrations

Migrations are plain SQL files in
[migrations/](https://github.com/nekzabirov/Casino-Game-Aggregator/tree/main/migrations), numbered
`NNNN_description.sql`, applied in order by the `migrate` binary and embedded into the binaries at
compile time (`crates/store/build.rs` makes Cargo rebuild when the directory changes).

- **Never edit an applied migration.** `sqlx` stores a checksum of every applied file, and a
  changed file fails `migrate` on every database that already ran it.
- **Add a new numbered file** for every schema change, with the next free number.
- Prefer changes that the running server tolerates: queries name their columns explicitly, so an
  added column does not break prepared statements in a running process.

## Project structure

```
gamehub/
├── Cargo.toml              workspace members and shared dependency versions
├── rust-toolchain.toml     compiler pin
├── Dockerfile
├── docker-compose.yml      local Postgres, Redis, the server and the jobs
├── migrations/             one SQL file per schema change
├── proto/gamehub/v1/       operator contract (gateway, webhook) and catalog images
├── proto/currency/v1/      optional currency service contract (client side)
├── docs/                   ERRORS.md, OPERATOR-INTEGRATION.md, wiki/
└── crates/
    ├── core/               gamehub-core: money, identities, error codes, logging, metrics
    ├── partner-sdk/        gamehub-partner-sdk: Partner / SportbookPartner traits, kit
    ├── partners/
    │   ├── onegamehub/  gamingflow/  gambutsoft/  skyline/
    │   ├── pragmatic/  pateplay/  tech01casino/  tech01sport/
    │   └── registry/       gamehub-partners: one Cargo feature per partner
    ├── engine/             gamehub-engine: use cases
    ├── api/                gamehub-api: gRPC services and the webhook router
    ├── store/              gamehub-store: Postgres, one module per table
    ├── cache/              gamehub-cache: Redis
    ├── wallet/             gamehub-wallet: operator wallet client
    ├── currency/           gamehub-currency: currency service client
    ├── storage/            gamehub-storage: S3 image uploads
    └── app/                gamehub: the binaries and examples/fake_operator.rs
```

Dependencies point one way: `app -> api -> engine -> store/cache/wallet/storage/partners -> core`,
and `app` also uses `currency`.
A partner crate depends only on `partner-sdk` and `core`; it cannot reach the database by
construction. See [Architecture](Architecture).

## Conventions

From [AGENTS.md](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/AGENTS.md):

- Comments explain *why*, not *what*. Module docs (`//!`) carry the design reasoning; keep them
  accurate when behaviour changes. English only.
- No magic values: protocol strings, codes, timeouts and limits are named `const`s next to their
  use, with a doc comment saying where the value comes from.
- Money is `i64` nano units everywhere inside the hub; vendor amounts are converted at the edge
  with `partner_sdk::kit::money`.
- Idempotency is enforced by unique indexes in Postgres, not by checks in code. A vendor retry
  must find the original leg and get the original answer.
- A refusal (definite "no") and an unknown outcome (timeout, transport error) are different
  things and are kept apart all the way to the vendor response; never collapse them.
- Each vendor crate owns its wire format (`dto.rs`), launch and catalog calls (`lib.rs`) and
  webhook parsing (`webhook.rs`). Vendor-specific logic stays inside `crates/partners`; the rest
  of the code dispatches by the `partners.integration` string through the registry.
- Partner credentials and settings live in the `partners.config` JSONB column, never in code or
  env vars. A new account of an existing vendor is a database row, not a release.
- Unit tests live next to the code; tests that need live services live in `tests/live.rs` and are
  `#[ignore]`d.
- Errors use `thiserror` enums in libraries and `anyhow` only in binaries.
- Logs are one JSON object per line with a stable `event` field; `event` values and metric names
  are part of the operational contract and must not be renamed.

Do not rename proto packages, services, RPCs, messages or fields, HTTP paths (`/__health`,
`/webhook/{partner}`), env var names or their defaults, ports, binary names, metric names or log
`event` values. Do not commit credentials, real operator or partner identifiers, or production
hostnames; tests use neutral values (`demo_operator`, `example.com`, `s3cret`).

## Pull requests

Keep each pull request focused, add tests for the behaviour you change, and complete the checklist
in the pull request template: the three cargo checks pass, and `README.md` and `docs/wiki/` are
updated or not affected. See
[CONTRIBUTING.md](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/CONTRIBUTING.md).

To add a vendor, see [Adding a Provider](Adding-a-Provider).
