# Freespins and Freebets

Casino free rounds ("freespins") and sportsbook freebets are both issued **at the vendor**. The hub
records casino grants in its `freespins` table, because vendors refer to them in later callbacks
and the operator must recognise them on its wallet; freebets live entirely at the vendor.

## Three names for one grant

| Name | Who chooses it | Where it is used |
|---|---|---|
| **hub id** | the hub (`freespins.id`, a number) | returned by `CreateFreespin`; the only name the **vendor** ever gets |
| **operator reference** | the operator (`CreateFreespinRequest.reference`, optional) | the name the hub uses towards the **operator's wallet**; also the operator's idempotency key |
| **vendor reference** | the vendor | only for grants the vendor created itself (`external` grants) |

The operator reference is unique per operator. The vendor always gets the hub id because the
vendor's namespace is shared by the whole account and never frees a number, while an operator's
counter is small and its own. On the wallet side, the hub names the grant by the operator's
reference, or by the hub id when the operator gave none.

## Issuing a grant (casino)

1. **`FreespinPresetsCasino { game }`** returns what the serving vendor allows for this game, in
   the vendor's own shape (a `google.protobuf.Struct`). For example OneGameHub returns `paylines`
   and `freespinEnable`; GamingFlow `freeroundSupported`, `baseBet`, `linesCount`; Pragmatic Play
   `totalBet.minimal` and `rounds.minimal`. Some integrations return an empty object, which means
   "no constraints reported". Pass the object back unchanged.
2. **`CreateFreespin`** with `game`, `player_id`, `amount` (bet per round, nano), `count`,
   `currency`, `presets`, and optionally `reference` and `duration_seconds`:
   - `count` and `amount` must be greater than zero (`INVALID_ARGUMENT`).
   - The game's serving partner must have `freespin_enable` for it, otherwise `UNSUPPORTED`; an
     integration without grant support also answers `UNSUPPORTED`.
   - If a grant with this `reference` already exists for the operator, its hub id is returned and
     nothing else happens: retries are safe.
   - The row is written first (its id is the reference the vendor receives), then the vendor is
     called with the player named as `<operator>-<player_id>`, the game's symbol at that partner,
     a start of now and an end of now plus `duration_seconds` (default 30 days).
   - If the vendor says the grant already exists under this hub id, that counts as success. Any
     other vendor error deletes the row and is returned (`VENDOR_REFUSED` or `INTERNAL`).
   - The response is the hub id.
3. **`LaunchCasino` with `freespin_id`** opens the session under the grant. `freespin_id` may be the
   operator reference or the hub id; the reference is looked up first, and the grant must belong to
   the calling operator. The session always opens at the partner that **issued** the grant, even if
   the provider route has moved since; if that partner, its link to the game or the game is
   disabled, the launch answers `UNSUPPORTED`. Some vendors bind the bonus to the session at this
   point (GamingFlow).
4. **`CancelFreespin`** with exactly one of `id` (hub id) or `reference`. The grant is revoked at
   the partner that issued it - even if that partner is now disabled - and the row is deleted only
   after the vendor confirms.

Which integrations support presets, grants and revocation is on [Providers](Providers).

## How free-round spins reach the wallet

A vendor callback for a free round names the grant (by the hub id it was given) or arrives on a
session opened under the grant. The hub then:

- attaches the grant to the round (`casino_rounds.freespin_id`);
- sends `PlaceSpin` / `SettleSpin` with `freespin_id` set to the operator's reference (or the hub id
  when there is none). Whether to charge or pay for a free-round leg is the operator's policy; the
  hub only reports that the leg belongs to a grant;
- skips zero-amount legs: a free round that the vendor reports with a bet of 0 produces no
  `PlaceSpin`, only the `SettleSpin` of its win, if any.

**Round counters kept by the hub.** Some vendors keep only the bonus id and ask the hub how many
rounds are left (GamingFlow). For them the callback says how many rounds to charge; the hub
decrements `freespins.count` before calling the wallet and answers with the remainder. An exhausted
grant is no longer mentioned in balance answers. A charge against a grant with no rounds left
fails the whole call before the wallet is touched.

**Grants on a separate vendor account.** Some vendors run free rounds on their own account and
credit only the total at the end (01.tech Casino `Freespins/Finish`). That callback names the grant
instead of a session; the hub finds it by the partner that was called (hub id first, then vendor
reference) and books one `SettleSpin` for the player and currency stored on the grant.

## Vendor-issued (`external`) grants

A vendor can create a grant in its own back office and notify the hub (01.tech Casino
`Freespins/Issue`). The hub:

1. reads the player as `<operator>-<player_id>` and checks that the operator is still routed to
   this partner;
2. finds the game by the vendor's symbol;
3. stores the grant with the vendor's reference and `external = true`; a bet level instead of an
   amount is kept in `presets.bet_level`;
4. treats a repeated notification with the same content as a no-op, and the same reference with
   different content as a conflict.

The operator has no promotion under such a grant, so its wins must reach the wallet as ordinary
money. `SettleSpin.freespin_external = true` tells the operator exactly that.

## Freebets (sportsbook)

**`CreateFreebet`** with `player_id`, `amount` (face value, nano), `currency`, and optionally
`reference` and `campaign`:

- The operator must have a sportsbook partner (`sportbook_connects`), otherwise `NO_ROUTE`; an
  integration without freebets answers `UNSUPPORTED`.
- `player_id` is required and `amount` must be greater than zero.
- The player is named to the vendor exactly as in the sportsbook token exchange,
  `<operator>-<player_id>`.
- `reference` is passed to the vendor as the idempotency key. Without `campaign`, the vendor
  campaign stored in the partner config is used (`freebetCampaignId` for 01.tech Sportsbook).
- The response is the vendor's freebet id. The hub stores nothing: the freebet lives at the vendor.

A bet placed with a freebet comes back as an ordinary stake with a zero amount, so the operator's
wallet sees a `Bet` of 0 for it and later a `Win` for its payout, like any other bet.

See also [API](API) and [Operator Integration](Operator-Integration).
