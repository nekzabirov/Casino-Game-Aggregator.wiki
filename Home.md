# Casino Game Aggregator

**Open-source casino game aggregation hub in Rust - one gRPC API, many game providers.**

gamehub sits between casino operators and game vendors. An operator integrates once, against a
single gRPC contract, and gets the catalogs, launches, free rounds and money callbacks of every
vendor the hub is connected to. Each vendor protocol lives in its own adapter crate behind the hub;
the operator never sees it.

The hub holds no balances. When a vendor reports a bet, a win or a rollback, the hub translates the
callback into a call on the operator's own wallet (`WebhookService`) and translates the answer back
into the vendor's protocol.

## Who it is for

- **Operators** (casinos, sportsbooks) that want one integration instead of one per vendor.
- **Platform teams** that run their own aggregation layer and want a small, auditable money path:
  idempotency enforced by unique indexes in Postgres, refusals kept apart from unknown outcomes,
  every vendor retry answered with the original result.
- **Developers adding vendors**: a new vendor protocol is one new crate; a second account of an
  existing vendor is one SQL row, not a release.

## What is inside

- Two products: **casino** (catalog, real and demo launch, free spins, spin callbacks) and
  **sportsbook** (SDK launch data, batched settlements, freebets).
- Eight vendor integrations: OneGameHub, GamingFlow, Gambutsoft, Skyline, Pragmatic Play, PatePlay,
  01.tech Casino and 01.tech Sportsbook. See [Providers](Providers).
- Four binaries from one image: the `gamehub` server and the `migrate`, `sync` and `rtp` jobs.
- PostgreSQL for the catalog and the money legs, Redis for sessions and locks, optional
  S3-compatible storage for catalog images.

## Map of the wiki

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Run the stack locally, create an operator and a partner, call the API, use the fake wallet |
| [Configuration](Configuration) | Every environment variable, the `partners.config` keys of each integration, the `operators` row |
| [Architecture](Architecture) | Components, request flows, data model |
| [API](API) | gRPC services and RPCs, authentication, tracing, errors, the HTTP surface |
| [Operator Integration](Operator-Integration) | What an operator implements and calls, step by step |
| [Deployment](Deployment) | Docker image, run order, Kubernetes notes, sizing, TLS |
| [Development](Development) | Toolchain, build and test, migrations, conventions |
| [Providers](Providers) | The eight integrations and what each supports |
| [Adding a Provider](Adding-a-Provider) | How to write a new vendor crate |
| [Freespins and Freebets](Freespins-and-Freebets) | Free-round grants, vendor-issued grants, sportsbook freebets |
| [Catalog Sync](Catalog-Sync) | The `sync` job, provider matching, routing, images |
| [RTP](RTP) | The `rtp` job and what the figure means |

The full design notes are in
[ARCHITECTURE.md](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/ARCHITECTURE.md); the error
vocabulary is in [docs/ERRORS.md](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/docs/ERRORS.md).

## License

Apache License 2.0. See [LICENSE](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/LICENSE).

Used in production at [1638.cloud](https://1638.cloud).
