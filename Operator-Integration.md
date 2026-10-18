# Operator Integration

This page is for a platform that connects to the hub as an **operator**. It describes the whole
contract: what the operator calls, what the operator must implement itself, and in which order the
integration is brought up.

The hub is an aggregator of aggregators. It holds the integrations with game vendors (OneGameHub,
GamingFlow, Gambutsoft, Skyline, Pragmatic Play, PatePlay, 01.tech and others), merges their
catalogs into one and translates their incompatible callbacks into a single contract. The operator
does not know about vendors at all: it has one address, one set of methods and one error
vocabulary.

---

## 1. The two sides of the contract

The integration is two-way, and this is the most important thing to understand before starting.

| service | implemented by | called by | purpose |
|---|---|---|---|
| `GatewayService` | **the hub** | the operator | catalog, game launch, freespins, sportsbook, freebets |
| `WebhookService` | **the operator** | the hub | balance and money movements |

**The operator must run its own gRPC server** and implement `WebhookService` on it. This is not a
webhook in the "POST with JSON" sense: it is a gRPC service whose address is registered in the hub
as `operators.webhook_url`. Until it exists, the catalog can be read and demos can be launched, but
no real-money game will open — vendors query the balance synchronously, often while the session is
still being created.

Both contract files are in the repository:

```
proto/gamehub/v1/gateway.proto
proto/gamehub/v1/webhook.proto
```

Nothing else needs to be generated — this is the whole contract. Package: `gamehub.v1`.

Next to them is `proto/gamehub/v1/catalog.proto` — `GameService` and `ProviderService`, which write
the images of the shared catalog. They are not part of the operator integration: an operator only
reads images, from `ListCasino`.

---

## 2. Addresses and credentials

| | |
|---|---|
| hub gRPC | e.g. `hub.example.com:443`, over TLS |
| hub HTTP | the surface for VENDOR callbacks (`/webhook/<partner>`); the operator does not need it |
| catalog CDN | e.g. `https://cdn.example.com` — the base for image paths: URL = CDN base + `/` + path |
| `x-operator-id` | your `identity` (`operators.identity`) |
| `x-operator-key` | your secret (`operators.secret`), issued together with the identity |

The secret is handed over out of band; it never appears in documentation or in the repository.

The hub process itself serves plaintext gRPC on `GRPC_PORT` (default `9090`); TLS is terminated in
front of it by the deployment (load balancer or ingress). Connect to the public TLS endpoint, not to
the container port. See [Configuration](Configuration).

The operator's wallet address (`webhook_url`) is registered on the hub side. It is a full URI with
a scheme, for example `https://wallet.example.com:443`.

> **The scheme decides whether TLS is used.** `https://` makes the hub open a TLS connection
> (system and bundled root certificates). `http://` means plaintext HTTP/2. Pointing an `http://`
> URL at a TLS port sends the HTTP/2 preface in the clear: the TLS terminator on the other side
> answers nothing, and every call hangs silently until the timeout — no refusal, no connection.

A change of `webhook_url` (or of the secret, or disabling the operator) reaches every hub replica
within a few seconds: the operator row is cached in process memory only briefly, and the hub
reopens its channel when the address changes.

---

## 3. Authentication — in both directions

The same pair of gRPC metadata headers travels on **every** call in both directions:

| header | content |
|---|---|
| `x-operator-id` | the operator's `identity` |
| `x-operator-key` | its secret |

- The operator introduces itself to the hub in `GatewayService`. The hub compares the secret in
  constant time; a disabled operator is indistinguishable from a nonexistent one. A missing header
  and a wrong key get the same answer: `UNAUTHENTICATED`.
- **The hub introduces itself to the operator in `WebhookService` with the very same pair.** The
  operator MUST verify it. A one-way check protects only one side: anyone who learned the wallet
  address could move money through it.

Verify on every call, not once per connection: a connection lives for hours, a side may be disabled
in the meantime, and a disabled side must stop working immediately.

The secret travels in metadata, not in the body, because request bodies end up in trace logs in
full. No message of the contract has a secret field.

Optional: send `x-request-id` in the metadata of `GatewayService` calls. The hub attaches it to
every log line of that call, which lets a player complaint be traced through the hub.

---

## 4. Money

**All amounts are `int64` in nano units: by default 1 "human" unit = 1 000 000 000.** 10.50 EUR is
`10_500_000_000`. The scale is one for the whole deployment and is not transmitted in the contract
(a deployment that uses the optional currency service takes the scale from it). Floating point is
not used anywhere.

**The method sets the direction, not the sign.** `PlaceSpin` and `Bet` take money, `SettleSpin` and
`Win` give it, `RollbackSpin` and `RollbackBet` move it opposite to the leg they cancel. That is why
`amount` is always positive — there is no sign in the contract.

**`real` and `bonus` are two separate amounts, not a part and a whole.** Which one is spent first
is the operator's policy; the hub only shows them to the vendor.

**Idempotency is mandatory.** `id` is unique per leg. A repeat with the same `id` moves no money
and answers with **the same result** as the first call — the same movement `id` and a balance, not
an "already processed" error. Vendors resend callbacks on timeout, and on the hub side a resend is
indistinguishable from the first attempt until an answer has been received.

**The hub serialises money calls per player.** Money-moving callbacks for the same operator, player
and currency are executed one at a time across all hub replicas (a shared lock in Redis). Calls for
different players run concurrently.

**Timeouts.** The hub waits up to **10 seconds** for each wallet call (3 seconds to connect). Answer
well within that. If you cannot determine the outcome, say so explicitly (section 7) instead of
letting the call run into the timeout.

---

## 5. `GatewayService` — what the operator calls

All methods require the authentication metadata from section 3. The full message reference is in
[API](API).

### `ListCasino`

The whole catalog available to this operator. Games and providers come as separate lists, so a
provider is not repeated in each of thousands of games.

The response is large. Do not call it on every page view — the catalog changes rarely (games after
the scheduled catalog sync, weekly by default; RTP after the daily recalculation; images when they
are edited). The intended pattern is to pull it periodically into your own database and serve
players from there. Raise your client's maximum inbound message size: many gRPC clients default to
4 MB, which a full catalog can exceed.

A game is listed only if its provider is routed for this operator to at least one partner that
carries this game. Capabilities come from the partner that actually serves the game for you.

Fields of a game:

| field | meaning |
|---|---|
| `identity` | **the canonical slug — the only key the operator launches a game by** |
| `name` | display name |
| `provider` | provider slug, a key into the `providers` list |
| `images` | map `1x1` / `2x3` / `4x3` / `3x2` → **path** without host and without a leading `/`, e.g. `casino/game/book_of_dead/2x3-1a2b3c4d5e6f.webp`. URL = `https://cdn.example.com/` + path. Any key may be absent |
| `tags`, `locales`, `platforms`, `play_lines` | as is |
| `demo_enable`, `freespin_enable`, `bonus_buy_enable`, `jackpot_enable` | what the game supports with its serving partner |
| `rtp` | **absent ≠ 0**: there were no bets in the recalculation window, the value is not measured |

A provider has `identity`, `name`, `tags` and the same `images` map, where `3x2` is the horizontal
logo.

Image paths are content-addressed (`casino/game/<identity>/<key>-<hash>.<ext>`,
`casino/provider/<identity>/<key>-<hash>.<ext>`): a changed image always gets a new path, and the
object under a path never changes. They can therefore be cached indefinitely.

### `LaunchCasino`

Real-money launch. Returns a URL to give to the player (iframe or new window).

```
game        slug from ListCasino
player_id   the player IN THE OPERATOR'S TERMS — the hub neither creates nor stores players
currency    ISO code
locale      game UI language
lobby_url   where the game sends a player who leaves it
platform    PLATFORM_DESKTOP | PLATFORM_MOBILE
freespin_id optional — the grant the session is opened for
player      optional PlayerProfile
```

`player_id` is whatever the operator identifies the player by. Exactly this string comes back in
every wallet call. The hub does not interpret it.

`player` (`PlayerProfile`: `country` as ISO-3166 alpha-2 in upper case, `first_name`, `last_name`,
`nickname`, `birth_date` and `registered_at` as ISO-8601 UTC, `gender` as `m`/`f`, `email`) is
optional as a whole. Most vendors need only the player id and currency, but some refuse to open a
session without a country (geo restrictions) or a birth date (age check). An empty field means
"the operator does not know".

`freespin_id` is passed **at launch** because some vendors bind a bonus when the session is created
and cannot attach it later. A session opened without a grant does not become a bonus session. It
accepts either your own `reference` from `CreateFreespin` or the hub's grant id. The grant must
belong to you, and the session is opened at the partner that issued the grant, regardless of the
current provider route; if that partner no longer serves the game, the launch fails with
`UNSUPPORTED`.

An unknown game and a game that is not routed for you both answer `NO_ROUTE`.

If the deployment runs the optional launch proxy (`PROXY_BASE_DOMAIN`), the URL may point to the
proxy instead of the vendor's host. This is transparent to the operator.

### `LaunchCasinoDemo`

The same without a player and without a profile. It moves no money, and no callbacks follow it.
Useful for a storefront and for checking routes before the wallet is written. A game whose serving
partner has no demo answers `UNSUPPORTED`.

### `FreespinPresetsCasino` → `CreateFreespin` → `CancelFreespin`

`FreespinPresetsCasino` is asked **before** a grant is created and returns the vendor's preset for
this game as is, as a nested `Struct` — every partner has its own: OneGameHub — `paylines`,
`freespinEnable`; GamingFlow — `baseBet`, `linesCount`, `freeroundSupported`; Pragmatic Play —
`totalBet.minimal`, `rounds.minimal`; PatePlay — `stake.minimal`, `rounds.minimal`. Whatever comes
back, the operator puts into `CreateFreespin.presets` without rewriting it.

`CreateFreespin` takes `game`, `player_id`, `amount` (bet per round, nano), `count`, `currency`,
`presets`, and optionally `reference` and `duration_seconds` (default window: 30 days). Pass your
own `reference`:

- the hub names the grant by it **in wallet calls** (`freespin_id`), so the operator recognises its
  own promotion on a spin and can count wagering or pay out by its own rules. Without a reference
  the hub uses its own grant id;
- it is also the idempotency key: a repeated `CreateFreespin` with the same reference returns the
  grant that already exists for it instead of creating a second one.

The response carries the hub's grant `id`. A game whose partner cannot do freespins answers
`UNSUPPORTED`; a grant the vendor rejected answers `VENDOR_REFUSED`, and nothing is kept.

`CancelFreespin` takes exactly one of `id` (the number `CreateFreespin` returned) or `reference`.
The grant is deleted on the hub side only after the vendor confirms the cancellation.

Details: [Freespins and Freebets](Freespins-and-Freebets).

### `OpenSportbook`

Returns not a link but the data needed to boot the vendor's SDK on the operator's side:
`integration` (whose SDK to load) and a `data` map — vendor-specific, e.g. `apiUrl`, `partnerId`,
`token`, `currency`. Request fields: `player_id`, `currency`, `locale`, `country`. Without
`player_id` it is guest mode: the line is visible, no bets, and no session is opened.

The sportsbook is enabled per operator by a separate route (`sportbook_connects`); a new operator
has none. Without it, sportsbook calls answer `NO_ROUTE`.

### `CreateFreebet`

Grants the player a freebet — a bet at the vendor's expense. The hub keeps NO record of it, and
that is intentional: the freebet is stored, shown to the player and redeemed entirely at the
vendor. It comes back to the operator as an ordinary bet with a ZERO stake (`Bet` with
`amount = 0`), and its payout arrives as an ordinary `Win` — that is where its own record appears.

`amount` is in nano, as everywhere. `reference` is the operator's idempotency key: a repeat under
the same reference does not grant a second freebet. `campaign` is usually empty: the vendor issues
campaign numbers and the default one is stored with the partner; the field exists for the case when
there are several campaigns and the operator chooses. The response `id` is the vendor's freebet id.

---

## 6. `WebhookService` — what the operator implements

Eight methods: `Balance`, four casino methods and three sportsbook methods. Everything that knows
about money is here. The hub holds no money and computes no balance: it translates the vendor's
callback into these calls, calls the operator and translates the answer back into the vendor's
protocol.

Spins and rounds are casino only: each of their legs has a `game`. A sportsbook bet uses its own
methods (`Bet` / `Win` / `RollbackBet`), without a game and without a round.

### `Balance`

`BalanceRequest { player_id, currency }` → `BalanceResponse { balance: Balance { real, bonus,
currency } }`.

The player's balance. The vendor asks for it in the middle of a game, including synchronously while
a session is being created — so it must answer fast and **must work before the first bet**.

### `PlaceSpin` — bet

A casino leg the operator may legitimately refuse: there may not be enough money, or the game may
be unknown (`GAME_NOT_FOUND`).

```
id           the leg id on the hub side = the operator's idempotency key
round_id     the round; all legs of one round carry the same value
player_id    the player in the operator's terms
game         game slug
amount       bet, nano, positive
currency     ISO
freespin_id  optional — the leg belongs to a grant
```

If `freespin_id` is present, whether the round is charged is the operator's decision. The hub only
reports that the leg belongs to a grant. `freespin_id` is your own `reference` if you gave one at
`CreateFreespin`, otherwise the hub's grant id.

### `SettleSpin` — win

Same fields as `PlaceSpin` plus `freespin_external`.

`player_id` is present even though the round already identifies the player. This is deliberate:
**a free-round win arrives WITHOUT a bet before it**, and then the operator has no round row to
take the player from. An implementation that looks the player up only through the round breaks on
the first freespin.

A win may also arrive before the bet of the same round: when one vendor callback carries both a bet
and a win, the hub books **the win first, then the bet** (debiting first would refuse a player whose
balance is covered only by the win). The callback is applied as a whole: if a later leg is refused,
the hub reverses the legs it already booked for that callback with `RollbackSpin`.

`freespin_external = true` means the grant was issued on the vendor side, not by the operator: the
operator has no promotion under this number, keeps no wagering for it and has nothing to pay out
from by its own rules. Such a win is ordinary money. From the number alone the operator could not
tell its own grant from a foreign one, so the hub says it.

### `RollbackSpin` — cancel

Takes the `id` of the leg **being cancelled** — one that has already arrived in `PlaceSpin` or
`SettleSpin`.

**If there is nothing to cancel, answer with success, not an error.** The vendor repeats the
cancellation until it gets an answer; an error on "not found" turns into an endless loop.

What the hub guarantees around rollbacks:

- a transaction that arrives from the vendor after its own rollback is refused by the hub and never
  reaches the operator;
- when both legs of a vendor transaction are cancelled, the win is reversed before the bet;
- the hub calls `RollbackSpin` only for legs the operator has confirmed (answered successfully). A
  leg whose answer never reached the hub is not reversed at the operator; if the vendor retries the
  transaction instead, the same leg is sent again under the same `id`.

### `CloseRound`

`CloseRoundRequest { round_id }`. The casino round is closed; no more legs will arrive for it. It
moves no money. A failure of `CloseRound` does not undo the money already booked. A sportsbook bet
has no close.

### The movement response

```
SpinResponse {
  id       the movement id on the OPERATOR side — the hub stores it for reconciliation
  balance  the balance AFTER the movement
}
```

The balance is returned together with the movement deliberately: it is what the vendor shows the
player, and a separate balance request after each leg would double the number of calls on every
spin. If `balance` is omitted, the hub reads it with an extra `Balance` call.

### Sportsbook: `Bet` / `Win` / `RollbackBet`

These arrive only for an operator with a connected sportsbook (`sportbook_connects`).

```
id         the bet leg id on the hub side = the operator's idempotency key
bet_id     the bet on the hub side; all legs of one bet carry the same value
player_id  the player in the operator's terms
amount     nano, positive (for Win: positive or 0)
currency   ISO
```

**Bet ids and bet leg ids are their own id space.** They do not overlap with casino spin and round
ids: bet leg `7` and spin `7` are different movements, and the operator must store them separately.
A shared idempotency key for both products would return the result of an unrelated spin for a bet,
without moving any money.

- **`Bet`** — a debit: the stake itself, or a charge-back on resettlement, when the vendor takes
  back a payout. The operator may refuse — there may not be enough money. On a charge-back the hub
  first reads `Balance` and debits at most the available `real` balance; the remainder is reported
  to the vendor as debt, which the vendor tracks on the bet itself.
- **`Win`** — a payout. **A loss arrives as a payout of `0`**: the bet is settled, and this is how
  the operator learns it — there is no separate bet close. There is no money reason to refuse a
  payout. `player_id` is present because a payout may be the first leg of a bet the operator sees.
- **`RollbackBet`** — cancels a leg by its `id`. If the leg never reached you — success, as with
  `RollbackSpin`.

The response is `BetResponse { id, balance }`: the same fields as `SpinResponse`. `balance` is
absent if there was nothing to cancel.

Settlements arrive hours after the stake and in batches; the hub settles each bet of a batch
separately, so one failing bet does not block the rest.

---

## 7. Errors

The reason for a refusal is a machine-readable code in the **`x-error-code`** metadata, in both
directions. The gRPC status code is not enough: `FAILED_PRECONDITION` covers both "not enough
money" and "limit exceeded", and the player is shown different dialogs for them. Do not parse
message text — it is written by people and translated.

An unknown code reads as `INTERNAL` and does not break parsing: a side may add its own.

### Refusal vs. unknown outcome

This is the most important distinction in the wallet contract. A **refusal** means "I answered and
said no — no money moved". An **unknown outcome** means "I do not know whether the money moved".
The hub decides which one it is from your gRPC status:

| your answer | how the hub reads it |
|---|---|
| `OK` | the movement is booked; the response `id` is stored |
| any status with `x-error-code: GAME_NOT_FOUND` | refusal, whatever the status |
| `UNIMPLEMENTED` | refusal (your `x-error-code`, or `UNSUPPORTED` without one): the method was not executed |
| `UNAVAILABLE`, `DEADLINE_EXCEEDED`, `UNKNOWN` | **unknown outcome** |
| any other non-OK status | refusal with your `x-error-code`, or `INTERNAL` if you sent none — still a refusal, no money moved |

On a **refusal** the hub answers the vendor with the vendor's own refusal code (a dedicated dialog
for `INSUFFICIENT_FUNDS` and `LIMIT_EXCEEDED`, a generic refusal otherwise). The pending leg stays
recorded, so if the vendor retries, the same `id` is sent again.

On an **unknown outcome** the hub answers the vendor with an internal error. This is the only
answer on which some vendors start a rollback cycle. The leg stays pending, and a vendor retry is
sent to you again under the same `id` — which is exactly why idempotency by `id` is mandatory.

Therefore: never answer a refusal on the merits with `UNAVAILABLE`, `DEADLINE_EXCEEDED` or
`UNKNOWN` — the vendor would go and cancel a movement that never happened. And use those statuses
when you genuinely do not know the outcome, rather than letting the call time out.

### What the operator answers with

| code | when | suggested gRPC status | what the player sees |
|---|---|---|---|
| `INSUFFICIENT_FUNDS` | not enough money | `FAILED_PRECONDITION` | the vendor's "top up" dialog |
| `LIMIT_EXCEEDED` | the bet exceeds the player's limit | `FAILED_PRECONDITION` | a limit dialog — the money IS there, this is not the same thing |
| `BALANCE_OVERFLOW` | the payout does not fit into the account: the operator's balance ceiling | `FAILED_PRECONDITION` | generic refusal; NO money moved |
| `PLAYER_BLOCKED` | account closed, self-exclusion | `PERMISSION_DENIED` | generic refusal |
| `PLAYER_NOT_FOUND` | no such player | `NOT_FOUND` | generic refusal |
| `CURRENCY_MISMATCH` | not the account's currency | `FAILED_PRECONDITION` | generic refusal |
| `GAME_NOT_FOUND` | the operator does not have the game the spin named | `NOT_FOUND` | generic refusal |

The hub does not interpret the status of a refusal beyond the table above; the status column is a
recommendation.

### What the hub answers the operator with (`GatewayService`)

| code | gRPC status | when |
|---|---|---|
| `UNAUTHENTICATED` | `UNAUTHENTICATED` | the pair is missing, wrong, or the operator is disabled |
| `NOT_FOUND` | `NOT_FOUND` | no such grant (or other named object) |
| `NO_ROUTE` | `FAILED_PRECONDITION` | the game is unknown or not routed for this operator; no sportsbook connected |
| `UNSUPPORTED` | `FAILED_PRECONDITION` | the serving partner cannot do it: demo, freespins |
| `INVALID_ARGUMENT` | `INVALID_ARGUMENT` | wrong field or number |
| `VENDOR_REFUSED` | `FAILED_PRECONDITION` | the vendor answered and refused (currency not enabled, game closed in the country, grant rejected). A retry gives the same answer |
| `BUSY` | `UNAVAILABLE` | a temporary failure before anything happened; retry |
| `INTERNAL` | `INTERNAL` | the vendor did not answer, or the partner is misconfigured: the outcome is unknown |

Only the code and a neutral message go out; vendor details stay in the hub's log.

### Logging

A refusal on the merits is an expected outcome, not a failure. Log it at `WARN`; keep `ERROR` for
unknown outcomes, otherwise the first losing streak of a player floods the error dashboard.

---

## 8. Onboarding order

1. **The operator is registered in the hub** — an `operators` row: `identity`, secret,
   `webhook_url`. Done by whoever runs the hub (there is no admin API; it is an SQL row).
2. **Provider routes exist** — which partner serves which provider for this operator
   (`casino_provider_connects`). The catalog sync creates a route for every provider that has
   none, for every enabled operator; routes can then be adjusted. Without a route a game answers
   `NO_ROUTE`.
3. **`ListCasino` works** — checks the credentials and the catalog. Nothing to implement yet.
4. **`LaunchCasinoDemo` opens** — checks routes and vendors without a wallet.
5. **The operator brings up `WebhookService`** and provides its address.
6. **`Balance` answers** — from this moment real sessions open.
7. **One real round end to end**: `PlaceSpin` → `SettleSpin` → `CloseRound`, including an
   idempotency check (repeat the same leg) and a rollback.

Steps 3 and 4 are available right after 1–2 and do not wait for the wallet.

The sportsbook is enabled separately, after step 6: a `sportbook_connects` row and one bet end to
end — `Bet` → `Win`, with a repeated leg and a `RollbackBet`.

---

## 9. Wallet implementation checklist

- [ ] gRPC server, `gamehub.v1.WebhookService`, all eight methods
- [ ] `x-operator-id` / `x-operator-key` verified on **every** call
- [ ] Amounts read and written as `int64` nano, no floating point
- [ ] Idempotency by `id`: a repeat returns the original result, not an error
- [ ] `RollbackSpin` / `RollbackBet` on an unknown `id` answer **success**
- [ ] `SettleSpin` works **without** a preceding `PlaceSpin` (freespin win, or a win booked before
  the bet of the same callback)
- [ ] An unknown game in a spin is refused with `GAME_NOT_FOUND` before any money moves
- [ ] Bet legs (`Bet` / `Win` / `RollbackBet`) are idempotent in their own id space, separate from
  spins; a `Win` of `0` settles the bet
- [ ] Refusals carry `x-error-code` and a status other than `UNAVAILABLE` / `DEADLINE_EXCEEDED` /
  `UNKNOWN`; those three only for "I do not know how it ended"
- [ ] Every answer well within 10 seconds
- [ ] `Balance` works before the first bet — sessions are opened on it
