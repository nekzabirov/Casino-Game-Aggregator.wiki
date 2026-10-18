# Catalog Sync

The `sync` binary copies the game catalogs of the casino partners into the hub's database and keeps
the provider routes in line with what the partners actually carry. It is a separate job, not part of
the server, so a sync that pulls tens of thousands of rows never competes with a game launch for
database connections.

Source: [crates/app/src/bin/sync.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/app/src/bin/sync.rs),
[crates/engine/src/sync.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/engine/src/sync.rs),
[crates/store/src/provider_connect.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/store/src/provider_connect.rs).

## Running it

```bash
sync                       # every enabled CASINO partner
PARTNER=onegamehub sync    # one partner row, by identity
```

With the local stack: `docker compose run --rm sync` (add `-e PARTNER=<identity>` for one partner).
The compose `cron` service runs it immediately on start and then every 7 days.

Schedule it about weekly: the catalog is a copy of what vendors carry, and it goes stale on its
own. Run it by hand with `PARTNER` when a new partner is added or one partner's catalog has drifted.

Exit status: the job fails if `PARTNER` names no enabled casino partner, or if every attempted
partner failed. One vendor under maintenance does not fail the run; its error is logged
(`sync.feed_failed` or `sync.catalog_write_failed`) and the others continue. Partner rows whose
`integration` is not compiled into the build are skipped (`sync.partner_skipped`). Sportsbook
partners are never synced: they have no games or providers.

## What one partner's sync does

1. Fetch the vendor's whole catalog (`Partner::catalog`). Each row carries the vendor's game
   symbol, the game name, the vendor's own provider name, the capability flags (demo, freespin,
   bonus buy, jackpot), locales, platforms and play lines.
2. Resolve every distinct provider name in the feed to a hub provider (below), creating new
   providers where needed.
3. For each game, compute the hub's game identity and insert the game if it does not exist.
4. Upsert the link `casino_partner_game_connects (partner, game)`: the vendor symbol
   (`external_id`) and the four capability flags.

Existing games are **not** overwritten: name, provider, images, tags, locales and platforms stay
as they are, so a second partner carrying the same title only adds a link. Links are updated on
every run. The sync does not delete or disable anything: a game that disappears from a vendor's
feed keeps its link until you disable it (`casino_partner_game_connects.enable = false`).

## Provider matching

The same studio is often spelled differently by different partners (`pragmatic` and
`pragmatic_play`, `egt` and `amusnet`). Without matching, its catalog would be imported twice.
Each provider name from the feed is resolved in four steps; the first that fires wins:

1. **Configured alias.** `providerAliases` in the partner's `config`, e.g.
   `{"egt": "amusnet"}`. The key is the slug of the vendor's spelling, the value the hub's provider
   identity.
2. **Learned alias.** The slug is already in `casino_providers.aliases` of some provider.
3. **Exact match.** The slug equals an existing provider identity.
4. **Matcher.** The names normalise to the same key **and** the catalogs overlap. Normalising
   lower-cases, drops everything that is not a letter or digit, and strips one corporate suffix
   (`entertainment`, `interactive`, `studios`, `studio`, `gaming`, `games`, `group`, `play`).
   The overlap is the share of the smaller catalog (by lower-cased game name) present in both, and
   must be at least 30%. When the matcher fires, the spelling is stored as an alias on the provider,
   so the next run resolves it at step 2.

Anything else is a new provider: its identity is the slug of the vendor's spelling and its name is
the spelling itself (`catalog.provider_created` in the log).

## Identity slugs

Game and provider identities are canonical slugs:

- ASCII letters and digits are kept and lower-cased;
- runs of whitespace and `_` become a single `_` (never leading or trailing);
- every other character is removed.

So `Brumby's 243` becomes `brumbys_243` and `Hold'n'Win` becomes `holdnwin`. A game's identity is
the slug of `<provider identity>_<game name>`, computed from the **resolved** provider, so two
partners carrying the same title from the same studio land on the same game row. The operator uses
this identity to launch the game.

## Routing

A game is visible to an operator only if its provider has an enabled route
(`casino_provider_connects`) at that operator to an enabled partner whose link to the game is
enabled. A provider can have several routes at one operator. For each game the most preferred of
those partners that carries it serves the game:

1. the route's own `priority`, when set, otherwise the partner's `partners.priority`;
2. then the partner identity.

Lower numbers win. A title missing at the first partner therefore falls back to the next one
instead of leaving the lobby. `ListCasino` and `LaunchCasino` use the same rule, so a game is always
launched at the partner whose capabilities `ListCasino` showed.

### Route reconciliation

After the partner catalogs are written (and unless every partner failed), the sync reconciles the
routes for every enabled operator:

- **Create**: a provider with no route row at an operator gets one, pointing at the best partner that
  has at least one enabled game of it (lowest `partners.priority`, then identity). This is how a
  new operator, or a new provider, becomes visible without manual SQL.
- **Repair**: a provider's **only** route that points at a partner carrying none of its games is
  moved to the best partner that does.
- **Never touched**: a working route, and a provider with several routes (that list is the
  operator's own choice).
- **Orphans**: providers that no enabled partner carries are counted.

The result is logged as `sync.routes_reconciled` (`created`, `repaired`, `orphaned`), followed by
`sync.dead_routes` listing enabled routes that serve no game at all.

To keep a provider away from an operator, keep a route row for it with `enable = false`: creation
only happens when the operator has no row at all for the provider. To prefer a partner for one
operator, add routes with explicit `priority` values.

## Images

The sync never writes images or tags. They are editorial data, edited through gRPC:

- `GameService/UpdateImage` and `ProviderService/UpdateImage` take the slug, an image key (`1x1`,
  `2x3`, `4x3`, `3x2`) and the file bytes.
- The hub checks the row exists, detects the format from the bytes (webp, png, jpeg, avif, gif;
  10 MiB at most), uploads the file to the S3 bucket under
  `casino/game/<identity>/<key>-<sha12>.<ext>` (or `casino/provider/...`) with
  `Cache-Control: public, max-age=31536000, immutable`, and writes that **path** into the row's
  `images` under that one key. Other keys are left alone.
- Rows store paths, never URLs: no host, no leading `/` (the database enforces both, and the key
  set). Clients build the URL as `<your CDN base>/<path>`. Because the key changes with the
  content, a new image never collides with a cached old one.

Storage is configured with the `S3_*` variables (see [Configuration](Configuration)); without them
`UpdateImage` answers `UNAVAILABLE`. These services have no access check, so expose them only to
trusted callers.
