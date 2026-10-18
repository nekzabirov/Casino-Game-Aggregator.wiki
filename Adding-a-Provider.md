# Adding a Provider

A new vendor **protocol** is one new crate plus a few registration lines; no other crate's logic
changes. A new **account** of a vendor that is already supported needs no code at all: insert
another `partners` row with the same `integration` (see [Configuration](Configuration)).

The steps below add a hypothetical casino vendor "Acme" with integration string `ACME`. Use an
existing crate as a reference while you write yours:
[gambutsoft](https://github.com/nekzabirov/Casino-Game-Aggregator/tree/main/crates/partners/gambutsoft) is a
compact example of a signed JSON webhook, and
[tech01sport](https://github.com/nekzabirov/Casino-Game-Aggregator/tree/main/crates/partners/tech01sport) of a
sportsbook.

## 1. Create the crate

```
crates/partners/acme/
├── Cargo.toml
└── src/
    ├── lib.rs        the Partner impl and `pub fn partner()`: catalog, launch, demo, freespins
    ├── webhook.rs    callbacks: signature check, parsing, rendering the answer, the vendor's codes
    └── dto.rs        shapes on the wire (serde structs)
```

`Cargo.toml` depends only on the SDK, `core` and ordinary libraries - never on `gamehub-store`,
`gamehub-engine` or `gamehub-api`. That boundary is what keeps vendor code away from the database:

```toml
[package]
name = "gamehub-partner-acme"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
license.workspace = true

[dependencies]
gamehub-core.workspace = true
gamehub-partner-sdk.workspace = true

async-trait.workspace = true
chrono.workspace = true
reqwest.workspace = true
serde.workspace = true
serde_json.workspace = true
```

## 2. Implement `Partner`

The trait lives in
[crates/partner-sdk/src/lib.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/partner-sdk/src/lib.rs):

```rust
#[async_trait]
pub trait Partner: Send + Sync + 'static {
    /// Matches `partners.integration`.
    fn integration(&self) -> &'static str;

    async fn catalog(&self, cfg: &PartnerConfig) -> Result<Vec<CatalogGame>, PartnerError>;

    async fn launch(&self, cfg: &PartnerConfig, ctx: &LaunchContext)
        -> Result<Launch, PartnerError>;

    async fn demo(&self, cfg: &PartnerConfig, ctx: &DemoContext) -> Result<String, PartnerError>;

    // Defaults: empty presets; grant and revoke answer Unsupported.
    async fn freespin_presets(&self, cfg: &PartnerConfig, symbol: &str)
        -> Result<FreespinPresets, PartnerError>;
    async fn grant_freespin(&self, cfg: &PartnerConfig, grant: &FreespinGrant)
        -> Result<(), PartnerError>;
    async fn revoke_freespin(&self, cfg: &PartnerConfig, reference: &str, symbol: &str)
        -> Result<(), PartnerError>;

    // Defaults: refuse every callback / answer 404.
    fn parse_webhook(&self, cfg: &PartnerConfig, request: &WebhookRequest)
        -> Result<Parsed, WebhookError>;
    fn render_webhook(&self, cfg: &PartnerConfig, request: &WebhookRequest,
        outcome: &WebhookOutcome) -> WebhookResponse;
}
```

A minimal `lib.rs`:

```rust
mod dto;
mod webhook;

use async_trait::async_trait;
use gamehub_core::PartnerError;
use gamehub_partner_sdk::webhook::{
    Parsed, WebhookError, WebhookOutcome, WebhookRequest, WebhookResponse,
};
use gamehub_partner_sdk::{
    kit, CatalogGame, DemoContext, Launch, LaunchContext, Partner, PartnerConfig,
};

pub const INTEGRATION: &str = "ACME";

pub struct AcmePartner {
    http: reqwest::Client,
}

impl Default for AcmePartner {
    fn default() -> Self {
        Self { http: kit::client() }
    }
}

#[async_trait]
impl Partner for AcmePartner {
    fn integration(&self) -> &'static str {
        INTEGRATION
    }

    async fn catalog(&self, cfg: &PartnerConfig) -> Result<Vec<CatalogGame>, PartnerError> {
        let url = format!("{}/games", cfg.require("apiUrl")?);
        let response = kit::send(INTEGRATION, self.http.get(url)).await?;
        let games: Vec<dto::Game> = kit::decode(INTEGRATION, response).await?;

        Ok(games.into_iter().map(dto::Game::into_catalog).collect())
    }

    async fn launch(&self, cfg: &PartnerConfig, ctx: &LaunchContext)
        -> Result<Launch, PartnerError> {
        // ctx.token is our session token: the vendor must quote it in every callback.
        // ctx.vendor_player_id is "<operator>-<player_id>", ctx.symbol the game at this vendor.
        todo!()
    }

    async fn demo(&self, cfg: &PartnerConfig, ctx: &DemoContext) -> Result<String, PartnerError> {
        todo!()
    }

    fn parse_webhook(&self, cfg: &PartnerConfig, request: &WebhookRequest)
        -> Result<Parsed, WebhookError> {
        webhook::parse(cfg, request)
    }

    fn render_webhook(&self, _cfg: &PartnerConfig, request: &WebhookRequest,
        outcome: &WebhookOutcome) -> WebhookResponse {
        webhook::render(request, outcome)
    }
}

pub fn partner() -> Box<dyn Partner> {
    Box::new(AcmePartner::default())
}
```

(The `todo!()` bodies are placeholders for this page only; a real crate implements them.)

What goes where:

- **Credentials** come from `cfg.require("key")` (missing key fails loudly with a config error) or
  `cfg.get("key")` / `cfg.list("key")` for optional settings. Never from env vars.
- **HTTP** goes through `kit::client()` (built once, with timeouts and a User-Agent) and
  `kit::send` (logs the call and records `gamehub_vendor_request_seconds`). `kit::decode` reads
  the body as text first so an HTML error page is not hidden. Use `kit::vendor(...)` for a refusal
  the vendor stated and `kit::transport(...)` for "no usable answer"; the hub maps them to
  `VENDOR_REFUSED` and `INTERNAL`.
- **Money** is nano inside the hub. Convert only at the edge with `kit::money`
  (`major_to_nano`, `minor_to_nano`, `nano_to_major`, `nano_to_minor`, ...).
- **Signatures**: `kit::sign::hmac_sha256_hex`, and `kit::jwt` for HS256 JWT bodies. Compare in
  constant time.
- **Launch**: return `Launch { url, external_token }`. Set `external_token` when the vendor mints
  its own session id and quotes only that id in callbacks: the hub stores it as a second key.
- **Catalog**: each `CatalogGame` carries the vendor's `symbol`, the game `name`, the vendor's
  `provider_name` in its own words, the capability flags (`freespin_enable`, `demo_enable`,
  `bonus_buy_enable`, `jackpot_enable`), `locales`, `platforms` and `play_lines`. Do not try to
  normalise provider names: the sync does that. See [Catalog Sync](Catalog-Sync).
- **Freespins** (optional): `FreespinGrant.reference` is the hub's grant id - give it to the vendor
  so that callbacks can quote it back. `amount` is the bet per round in nano. Return
  `PartnerError::AlreadyExists` when the vendor reports that this exact reference already exists,
  so a repeated create is treated as success. See [Freespins and Freebets](Freespins-and-Freebets).

## 3. Write the webhook

`parse_webhook` must verify the signature **before** reading anything else, then reduce the call to
the canonical form in `partner-sdk::webhook`:

| Vendor says | Canonical call |
|---|---|
| "how much money" | `WebhookCall::Balance` |
| "a bet and/or a win" | `WebhookCall::Money(MoneyCall { transaction, legs, round, bet, win, freespin_ref, round_close, charge_freespins })` |
| "cancel these transactions" | `WebhookCall::Rollback { transactions, reference }` |
| "I issued free rounds myself" | `WebhookCall::GrantFreespins(FreespinGrantCall { .. })` |

Return a `Parsed { session, call, nonce, player, freespin }`:

- `session` is our token (or the vendor's session id from `external_token`).
- `nonce`: set it if the vendor's scheme carries a single-use request id; the hub claims it in Redis
  before any side effect.
- `player`: set a `PlayerRef` only if the vendor genuinely addresses money or balance by player
  instead of by session; the value is the `<operator>-<player_id>` the hub gave the vendor.
- `freespin`: set only if the vendor names a grant instead of a session.

Errors: `WebhookError::Unauthorized` for a bad signature, `Malformed` for an unreadable call,
`Unsupported` for an unknown action, `Config` for a missing key.

`render_webhook` turns a `WebhookOutcome` into the vendor's response. Map every `Rejection` to the
vendor's own code. Keep `Rejection::Busy` (nothing moved, retry) apart from `Rejection::Internal`
(outcome unknown): many vendors start a rollback loop on their "unknown" code. Include the balance
in refusals when it is known.

Callbacks arrive at `/webhook/<partner identity>` and, for vendors that choose the action by path,
at `/webhook/<partner identity>/<tail>`; `request.path_tail()` gives the tail. Query string,
headers and the raw body are all in `WebhookRequest`.

A vendor without callbacks keeps the default `parse_webhook`, which refuses everything.

For a **sportsbook** vendor, implement `SportbookPartner`
([crates/partner-sdk/src/sportbook.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/partner-sdk/src/sportbook.rs))
instead: `integration`, `init` (guest SDK data), `open` (player SDK data), `parse_webhook` into a
`SportbookCall` (`Ping`, `ExchangeToken`, `Balance`, `Stake`, `Confirm`, `Settle`, `Rollback`),
`render_webhook`, and optionally `create_freebet`. Its `partner()` returns
`Box<dyn SportbookPartner>`.

## 4. Register the crate

**Workspace** - in the root
[Cargo.toml](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/Cargo.toml), add the member and the
workspace dependency:

```toml
[workspace]
members = [
    # ...
    "crates/partners/acme",
]

[workspace.dependencies]
gamehub-partner-acme = { path = "crates/partners/acme" }
```

**Registry** - in
[crates/partners/registry/Cargo.toml](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/partners/registry/Cargo.toml),
add an optional dependency and a feature, and list the feature in `default`:

```toml
[dependencies]
gamehub-partner-acme = { workspace = true, optional = true }

[features]
default = [..., "acme"]
acme = ["dep:gamehub-partner-acme"]
```

and push it in `PartnerRegistry::new`
([crates/partners/registry/src/lib.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/partners/registry/src/lib.rs)):

```rust
#[cfg(feature = "acme")]
all.push(gamehub_partner_acme::partner());
```

A sportsbook goes into the `sportbooks` vector instead. The registry test
`integrations_are_unique` counts the casino integrations; bump the expected number.

Nothing in `engine`, `api` or `store` names a vendor: they look the adapter up by
`partners.integration`.

## 5. Insert the partner row

```sql
INSERT INTO partners (identity, integration, name, type, priority, config)
VALUES ('acme', 'ACME', 'Acme', 'CASINO', 100,
        '{"apiUrl": "https://api.acme.example.com", "secret": "..."}');
```

Give the vendor the callback URL `https://<your-hub-host>/webhook/acme`. If the vendor publishes
the addresses it calls from, add them as `"allowIps": [...]` in `config`.

## 6. Sync the catalog

```bash
PARTNER=acme sync          # or: docker compose run --rm -e PARTNER=acme sync
```

The sync writes the games and links, merges providers with the ones already known, and creates
routes for providers that had none. Check the log for `sync.partner_done`, `catalog.provider_created`
and `sync.dead_routes`. If the vendor spells a provider differently from an existing one and the
matcher does not catch it, add `"providerAliases": {"their_slug": "our_identity"}` to `config` and
sync again. See [Catalog Sync](Catalog-Sync).

## 7. Tests to write

Unit tests live next to the code in `#[cfg(test)] mod tests` and use fixtures copied from the
vendor's documentation or recorded traffic (with neutral values: `demo_operator`, `example.com`,
`s3cret`):

- **Signature**: a valid callback is accepted; a tampered body, a missing header and a wrong key
  are rejected as `Unauthorized`; nothing is parsed before the check.
- **Parsing**: every action maps to the right `WebhookCall`, with amounts converted to nano exactly
  (including rounding edge cases), the right `transaction`, `round`, `round_close` and grant
  reference; unknown actions are `Unsupported`.
- **Rendering**: every `Rejection` variant produces the vendor's code and HTTP status; `Busy` and
  `Internal` stay distinct; success echoes what the vendor requires (transaction id, round,
  balance in its units).
- **Catalog and launch**: the vendor's catalog fixture decodes into the expected `CatalogGame`s;
  the launch request carries the token, player and symbol in the right fields.

Then run the full checks:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --locked
```

Finally, add the integration to [Providers](Providers) and its `config` keys to
[Configuration](Configuration) in the same pull request (see the documentation rule on
[Development](Development)).
