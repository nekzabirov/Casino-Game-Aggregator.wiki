# Providers

A **partner** is a vendor account: one row in `partners`. Its `integration` column picks the code
that speaks the vendor's protocol - one crate under
[crates/partners/](https://github.com/nekzabirov/Casino-Game-Aggregator/tree/main/crates/partners). Several rows
can share one integration (two accounts of the same vendor), each with its own `config` and its own
callback address `/webhook/<identity>`.

Eight integrations are compiled in by default:

| Vendor | `integration` | Product | Crate |
|---|---|---|---|
| OneGameHub | `ONEGAMEHUB` | casino | `gamehub-partner-onegamehub` |
| GamingFlow | `GAMINGFLOW` | casino | `gamehub-partner-gamingflow` |
| Gambutsoft | `GAMBUTSOFT` | casino | `gamehub-partner-gambutsoft` |
| Skyline | `SKYLINE` | casino | `gamehub-partner-skyline` |
| Pragmatic Play | `PRAGMATIC` | casino | `gamehub-partner-pragmatic` |
| PatePlay | `PATEPLAY` | casino | `gamehub-partner-pateplay` |
| 01.tech Casino | `01TECHCASINO` | casino | `gamehub-partner-tech01casino` |
| 01.tech Sportsbook | `01TECHSPORT` | sportsbook (`type = 'SPORTBOOK'`) | `gamehub-partner-tech01sport` |

The `config` keys of each integration are on [Configuration](Configuration#partner-configuration).

## Capabilities

| Integration | Catalog sync | Launch | Demo | Freespin presets | Grant | Revoke | Webhook |
|---|---|---|---|---|---|---|---|
| `ONEGAMEHUB` | API feed | yes | yes | yes | yes | yes | yes |
| `GAMINGFLOW` | API feed | yes | yes | yes | registers the id (see below) | no-op | yes |
| `GAMBUTSOFT` | API feed, per currency | yes | yes | - | - | - | yes |
| `SKYLINE` | API feed | yes | yes | empty | yes | yes | yes |
| `PRAGMATIC` | API feed | yes | yes | static minimums | yes | yes | yes |
| `PATEPLAY` | built-in list | yes (URL built locally) | yes | static minimums | yes | yes | none |
| `01TECHCASINO` | API feed | yes | yes | empty | yes | yes | yes, incl. vendor-issued grants |
| `01TECHSPORT` | - | SDK data | guest mode | - | freebets | - | yes |

"-" means the trait default: freespin calls answer `UNSUPPORTED`. "Empty" presets mean the vendor
reports no constraints, not that grants are unsupported. Whether a demo or a grant is offered for a
particular game also depends on the `demo_enable` / `freespin_enable` flags the catalog sync stored
for that game at that partner.

| Integration | Callback authentication | Wire amounts |
|---|---|---|
| `ONEGAMEHUB` | our session token in the `extra` query parameter; the vendor's `hash` is not verified | integer minor units |
| `GAMINGFLOW` | `X-Signature: <keyId>=<hex>` HMAC-SHA256 over nonce + timestamp + body, `X-Subject: casino:<casinoId>`, `X-Timestamp` within 600 s, `X-Nonce` single use | integer minor units |
| `GAMBUTSOFT` | `X-Signature` HMAC-SHA256 hex over the raw body (`secretKey`) | major units, decimal |
| `SKYLINE` | the body is an HS256 JWT signed with `jwtSecret`; responses are signed the same way | integer minor units |
| `PRAGMATIC` | our session token in the `token` field; the vendor's `hash` is not verified | major units, decimal |
| `PATEPLAY` | no callbacks (outgoing calls carry `x-api-key` and `x-api-hmac`) | major units (grants) |
| `01TECHCASINO` | `X-REQUEST-SIGN` HMAC-SHA256 hex over the raw body (`authToken`), optional currency allowlist | major-unit decimal strings |
| `01TECHSPORT` | `betting-signature: t=<unix>, v1=<hmac>` HMAC-SHA256 over `<t>.<body>`, timestamp within 300 s, several keys accepted | signed major-unit decimal strings |

Any partner can additionally restrict callbacks to an IP allowlist with the `allowIps` config key.

## OneGameHub (`ONEGAMEHUB`)

- One RPC endpoint, `https://<gateway>/integrations/<partner>/rpc`, action chosen by a parameter.
  Catalog is one `available_games` call; the provider comes from `provider` (or `brand`).
- Launch `real_play` / demo `demo_play`. The vendor mints no session id: callbacks echo our token.
- Freespins: presets return `paylines` and `freespinEnable` from the feed; grants via
  `freerounds_create` (bet in minor units), revocation via `freerounds_cancel`. An "already exists"
  answer for our reference is treated as success.
- Callbacks arrive as GET with everything in the query string: `balance`, `bet`, `win`, `cancel`.
  Bet and win are separate calls; `ext_round_finished=1` closes the round.
- Answers are always HTTP 200 JSON; refusals use `ERR001`-`ERR004` in the body.

## GamingFlow (`GAMINGFLOW`)

- JSON-RPC 2.0. Catalog is one `Game.List` call; free-round support comes from the `FR` tag.
- Launch is `BankGroup.Set`, `Player.Set` (one vendor player per currency), then `Session.Create`;
  the vendor's own `SessionId` is stored as a second session key. Demo uses `Session.CreateDemo`.
- Freespins: the vendor binds a bonus id to the **session** (`BonusId` at launch) and the free-round
  counter is kept by the hub. `CreateFreespin` registers the id with `Bonus.Set`; revocation is a
  local deletion (the vendor has no bonus deletion). Callbacks report `chargeFreerounds` and the hub
  answers with `freeroundsLeft`.
- Callbacks: `getBalance`, `withdrawAndDeposit` (bet and win in one call), `rollbackTransaction`.
  Responses are signed back with the request's nonce and timestamp.
- Error code `8` ("unknown") is used only for an unknown outcome, because it starts the vendor's
  rollback cycle.

## Gambutsoft (`GAMBUTSOFT`)

- Catalog: a form-encoded login to the office API, then the game list per currency; lists overlap
  and are deduplicated. Every game is demo-capable; none is marked for free spins.
- Launch: `openGame`, signed with `X-Signature` over the exact body; the vendor mints the session
  id. This is the only integration that sends a callback URL with each launch (`callbackUrl`).
- No freespin support.
- Callbacks (`cmd`): `getBalance`, `writeBet` (bet and win in one call), `rollback`. Live games may
  ask for the balance before a session exists, naming the player by `login`; the hub answers that
  balance-only call by player.
- A refusal is HTTP 400 with `status: "fail"`.

## Skyline (`SKYLINE`)

- One endpoint for everything, action in the message; every request and response body is an HS256
  JWT. Catalog is `game_list`; the provider name comes from `providerName`.
- Launch `game_launch` (demo with `demo: true`). The vendor mints no session id.
- Freespins: grants with `bonus_award` (bet in minor units), revocation with `bonus_cancel`. Our
  grant id comes back as `bonus` in callbacks; free rounds arrive with `bet_amount: 0`.
- Callbacks: `get_balance`, `update_balance` (bet and win in one call), and `update_balance` with
  `is_refund` for rollbacks. Always HTTP 200; refusals replace the result (`105` funds, `106`
  otherwise).

## Pragmatic Play (`PRAGMATIC`)

- Catalog from `getCasinoGames`; the provider is always "Pragmatic Play"; bonus-buy and jackpot
  flags come from the game features.
- Launch and demo through `game/url` with `playMode` `REAL` / `DEMO`. Outgoing calls are signed
  with an MD5 `hash` over the sorted parameters plus `secretKey`.
- Freespins: presets are static minimums (`totalBet.minimal`, `rounds.minimal`); grants through the
  FreeRounds bonus API (bet in major units), revocation through bonus cancel.
- Callbacks are chosen by path: `authenticate.html`, `balance.html`, `bet.html`, `result.html`,
  `bonusWin.html`, `jackpotWin.html`, `endRound.html`, `adjustment.html`, `refund.html`. Fields
  are read from the query string or the form body. A win is `amount` plus `promoWinAmount`.
- Always HTTP 200; refusals use the `error` field.

## PatePlay (`PATEPLAY`)

- The vendor has no catalog API: the crate ships a built-in list of games, all free-spin and demo
  capable. Removing a row from that list looks to the sync like a delisted game.
- Launch and demo URLs are built locally from `gameLaunchUrl` / `gameDemoLaunchUrl`; no server call.
- Freespins: grants through `/bonuses/create` and revocation through `/bonuses/cancel`, signed with
  `x-api-hmac` over the exact JSON body. Stakes are major-unit strings with two decimals.
- No webhook: the crate keeps the default `parse_webhook`, which refuses every callback.

## 01.tech Casino (`01TECHCASINO`)

- Twirp over JSON, method chosen by path, every call signed with `X-REQUEST-SIGN`. Catalog from
  `Game/List`; the game symbol is the vendor's `ref` (or `provider:id`).
- Launch `Launcher/Real` with a full player profile (placeholders when the operator does not know
  a field), demo `Launcher/Demo`.
- Freespins: grants with `Freespins/Issue`, revocation with `Freespins/Cancel`. Free rounds live on
  a separate account at the vendor: spins move no money, and `Freespins/Finish` credits the total
  win for the whole grant, naming the grant instead of a session.
- **Vendor-issued grants**: the vendor can notify the hub of a grant created on its side
  (`Freespins/Issue` callback). The hub records it as an `external` grant; see
  [Freespins and Freebets](Freespins-and-Freebets).
- Callbacks: `Player/Balance`, `Round/BetWin` (typed legs, each cancellable separately),
  `Round/Finish`, `Round/Rollback`, `Freespins/Issue`, `Freespins/Finish`. The player is named in
  callbacks, so money can be addressed by player when the session is gone.
- `currencies` restricts the currencies served by an account; refusals are HTTP 400/500 with the
  vendor code in `meta.api_code`.

## 01.tech Sportsbook (`01TECHSPORT`)

- Implements `SportbookPartner`, not `Partner`: no catalog, no launch URL. `OpenSportbook` returns
  `partnerId` and `apiUrl` (guest mode), plus `token`, `currency` and `locale` for a player.
- The vendor calls the hub by path: `ping`, `create-private-token` (single-use token exchange),
  `get-user` (balance by player), `prepare-credit-bet` (stake), `credit-bet` (bet id
  confirmation), `debit-bet-by-batch` (settlements), `rollback-bet-by-batch`; and for the wheel of
  fortune `credit`, `debit-by-batch`, `rollback-by-batch`.
- Settlements are batched with an outcome per item. A negative settlement (resettlement) takes what
  the balance holds and reports the remainder as `debt`.
- Freebets through the vendor's `create-freebet` API; a bet placed with a freebet arrives as a
  zero-amount stake.
- Always HTTP 200 with a `code` in the body; codes are listed in
  [docs/ERRORS.md](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/docs/ERRORS.md).

## Building with fewer integrations

Each integration is a Cargo feature of the registry crate (`gamehub-partners`), all enabled by
default. A build can carry only the vendors it needs; a partner row whose `integration` is not
compiled in is skipped by `sync` and its callbacks answer `404`.

To add a vendor, see [Adding a Provider](Adding-a-Provider).
