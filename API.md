# API

The hub exposes three gRPC services on the gRPC port (default `9090`) and an HTTP surface on the
HTTP port (default `8080`). It also **calls** one gRPC service that the operator implements.

Proto files:
[gateway.proto](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/proto/gamehub/v1/gateway.proto),
[catalog.proto](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/proto/gamehub/v1/catalog.proto),
[webhook.proto](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/proto/gamehub/v1/webhook.proto).
All three are in package `gamehub.v1`.

The gRPC server is plaintext HTTP/2 and does not enable server reflection; give clients the proto
files (see [Getting Started](Getting-Started#call-the-api)).

## Conventions

- **Money** is `int64` in nano units everywhere, positive; the method sets the direction.
- **Games and providers** are named by the hub's slug (`identity`), as `ListCasino` returns it.
- **Players** are the operator's own ids. The hub neither creates nor stores players.
- **Images** are paths without host and without a leading `/`
  (`casino/game/book_of_dead/2x3-1a2b3c4d5e6f.webp`); the client prefixes its CDN address.
  Image keys are `1x1`, `2x3`, `4x3`, `3x2`, each optional.

## Authentication

Every `GatewayService` call carries the operator's credentials in gRPC metadata:

| Metadata | Value |
|---|---|
| `x-operator-id` | `operators.identity` |
| `x-operator-key` | `operators.secret` |

The pair is checked on every call, not once per connection, in constant time. A missing header, a
wrong key and a disabled operator all get the same `UNAUTHENTICATED`. No request body carries the
operator id.

The hub presents **the same pair** to the operator when it calls `WebhookService`, and the operator
must verify it.

`GameService` and `ProviderService` do **not** read operator metadata and have no access check:
they edit the catalog shared by all operators. Expose them only to trusted callers.

## Tracing

Send `x-request-id` in the metadata of any call to the hub. Every log line written while serving
the call carries it as `traceId`, together with the `rpc` name, so one player journey can be
followed across the operator's services and the hub. The hub logs one JSON object per line with
`ts`, `level`, `service`, `env`, `msg`, `logger`, `event` and the call fields.

## GatewayService

The operator's single entry point. No money moves through it: money moves when vendor callbacks
arrive and the hub calls the operator's wallet.

| RPC | Request | Response | What it does |
|---|---|---|---|
| `ListCasino` | `ListCasinoRequest {}` | `games[]`, `providers[]` | The catalog visible to this operator: games routed to at least one partner that carries them, and the providers of those games. Capabilities (`demo_enable`, `freespin_enable`, `bonus_buy_enable`, `jackpot_enable`) come from the serving partner. `rtp` is absent until measured. |
| `LaunchCasino` | `game`, `player_id`, `currency`, `locale`, `lobby_url`, optional `freespin_id`, `platform`, optional `player` profile | `url` | Real-money launch. `freespin_id` opens the session under a grant (operator reference or hub id). The profile is passed to vendors that need it. |
| `LaunchCasinoDemo` | `game`, `currency`, `locale`, `lobby_url`, `platform` | `url` | Demo; no player, no money, no callbacks. `UNSUPPORTED` when the serving partner has no demo for the game. |
| `FreespinPresetsCasino` | `game` | `presets` (`google.protobuf.Struct`) | What the vendor allows in a grant for this game, in the vendor's own shape. Pass it back unchanged in `CreateFreespin`. |
| `CreateFreespin` | `game`, `player_id`, `amount` (bet per round, nano), `count`, `currency`, `presets`, optional `reference`, optional `duration_seconds` | `id` | Issues a free-round grant at the serving partner. `count` and `amount` must be greater than zero. `reference` is the operator's id and idempotency key. Default lifetime 30 days. |
| `CancelFreespin` | `id` or `reference` | empty | Revokes a grant at the partner that issued it, then deletes it. Exactly one of the two must be set. |
| `OpenSportbook` | optional `player_id`, `currency`, `locale`, `country` | `integration`, `data` (map) | Sportsbook SDK data. Without `player_id` it is guest mode: no session, no bets. |
| `CreateFreebet` | `player_id`, `amount` (nano), `currency`, optional `reference`, optional `campaign` | `id` (the vendor's freebet id) | Issues a freebet at the operator's sportsbook vendor. `amount` must be greater than zero. |

`Platform` is `PLATFORM_DESKTOP` or `PLATFORM_MOBILE`; `PLATFORM_UNSPECIFIED` is treated as
desktop. The `PlayerProfile` fields (`country`, `first_name`, `last_name`, `nickname`,
`birth_date`, `registered_at`, `gender`, `email`) are all optional; an empty field means "unknown".

Free rounds and freebets are described on [Freespins and Freebets](Freespins-and-Freebets). The
full operator walkthrough, including the order of calls and edge cases, is on
[Operator Integration](Operator-Integration).

## GameService and ProviderService

Image editing for the shared catalog. An image written here changes for every operator at once.

| Service | RPC | Request | Response |
|---|---|---|---|
| `GameService` | `UpdateImage` | `identity` (game slug), `key` (`ImageKey`), `file` (bytes) | `path` |
| `ProviderService` | `UpdateImage` | `identity` (provider slug), `key` (`ImageKey`), `file` (bytes) | `path` |

`ImageKey` is `IMAGE_KEY_1X1`, `IMAGE_KEY_2X3`, `IMAGE_KEY_4X3` or `IMAGE_KEY_3X2`;
`IMAGE_KEY_UNSPECIFIED` is rejected. The file must be a webp, png, jpeg, avif or gif image (detected
from its bytes) of at most 10 MiB. The hub stores it in its bucket under a content-derived key -
`casino/game/<identity>/<key>-<sha12>.<ext>` or `casino/provider/<identity>/<key>-<sha12>.<ext>` -
and writes only that path into the row, under that one key. The object is written with
`Cache-Control: public, max-age=31536000, immutable`; a new file always gets a new key.

Errors: `NOT_FOUND` (no such game or provider), `INVALID_ARGUMENT` (no key, empty, too large or
not an image), `UNAVAILABLE` (storage not configured or not answering). See
[Catalog Sync](Catalog-Sync#images).

## Errors

A refusal carries a gRPC status **and** a machine-readable reason in the `x-error-code` metadata,
sent in the trailers. The status alone is not enough: several different reasons share
`FAILED_PRECONDITION`. Clients should branch on `x-error-code`, never on the message text.

| `x-error-code` | gRPC status | When |
|---|---|---|
| `UNAUTHENTICATED` | `UNAUTHENTICATED` | credentials missing, wrong, or operator disabled |
| `NOT_FOUND` | `NOT_FOUND` | no such game, provider or grant |
| `NO_ROUTE` | `FAILED_PRECONDITION` | the game exists but is not routed for this operator (or the operator has no sportsbook) |
| `UNSUPPORTED` | `FAILED_PRECONDITION` | the serving partner cannot do this (demo, free spins, freebets) |
| `INVALID_ARGUMENT` | `INVALID_ARGUMENT` | a bad field or number |
| `VENDOR_REFUSED` | `FAILED_PRECONDITION` | the vendor answered and refused; a retry gets the same answer |
| `UNAVAILABLE` | `UNAVAILABLE` | image storage or its database is not configured or not answering |
| `BUSY` | `UNAVAILABLE` | a temporary failure before anything moved; a retry makes sense |
| `INTERNAL` | `INTERNAL` | the vendor did not answer, or a key is missing; the outcome is unknown |

Vendor messages never leave the hub: they go to the log, and the operator sees a neutral text.
The complete vocabulary, including the codes the operator's wallet answers with, is in
[docs/ERRORS.md](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/docs/ERRORS.md).

Each operator call has a 60-second ceiling, and the server sends HTTP/2 keepalive pings every
30 seconds (10-second timeout) on idle connections.

## WebhookService (implemented by the operator)

The hub calls the operator's wallet at `operators.webhook_url`, presenting `x-operator-id` and
`x-operator-key`. Each call has a 10-second timeout.

| RPC | Product | Meaning |
|---|---|---|
| `Balance` | both | the player's balance (`real`, `bonus`, `currency`) |
| `PlaceSpin` | casino | a bet; the only casino leg the operator may refuse |
| `SettleSpin` | casino | a win; `freespin_external = true` marks a grant issued by the vendor, not by the operator |
| `RollbackSpin` | casino | cancel the leg with this `id`; an unknown `id` is a success |
| `CloseRound` | casino | no more legs for this round; moves no money |
| `Bet` | sportsbook | a debit for a bet (stake or resettlement charge) |
| `Win` | sportsbook | a payout; a loss arrives as a win of 0 |
| `RollbackBet` | sportsbook | cancel the bet leg with this `id` |

The operator must be idempotent by the leg `id`, answer the balance after each movement, and name
refusals in `x-error-code` (`INSUFFICIENT_FUNDS`, `LIMIT_EXCEEDED`, `PLAYER_BLOCKED`, ...). `INTERNAL`
means "unknown outcome" and must never be used for a refusal on the merits. The full contract is on
[Operator Integration](Operator-Integration); a runnable reference double is
[fake_operator.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/app/examples/fake_operator.rs).

## HTTP surface

On the HTTP port (default `8080`):

| Path | Method | Purpose |
|---|---|---|
| `/__health` | GET | Liveness. Answers `200 ok`; it does not check the database or Redis. |
| `/webhook/{partner}` | any | Vendor callbacks. `{partner}` is the `partners.identity` of the row. Body, query string and headers are all passed to the partner crate. |
| `/webhook/{partner}/{*tail}` | any | Same, for vendors that choose the action by path (`.../balance.html`, `.../v2/a8r_casino.Round/BetWin`, `.../get-user`). |

Unknown paths answer `404` and are logged as `webhook.unrouted`. A callback for an unknown or
disabled partner answers `404 no such partner`; one from an address outside the partner's
`allowIps` answers `403`. Every other outcome, including refusals, is answered in the vendor's own
format by its partner crate.

On the metrics port (default `9464`):

| Path | Purpose |
|---|---|
| `/metrics` | Prometheus text exposition. See [Deployment](Deployment#metrics). |
