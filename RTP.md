# RTP

The `rtp` binary recalculates the **observed** return to player of each casino game from the money
the hub actually moved, and stores it on the game. Operators receive it as `Game.rtp` in
`ListCasino`.

Source: [crates/app/src/bin/rtp.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/app/src/bin/rtp.rs),
[crates/store/src/rtp.rs](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/crates/store/src/rtp.rs).

## What it computes

For every game that had bets in the window:

```
RTP = paid out / staked * 100     (rounded to 3 decimal places)
```

- **Which legs**: casino legs (`casino_spins`) of rounds whose `created_at` falls inside the window
  `[now - RTP_WINDOW_HOURS, now]`. The window is applied to the round's start, not to each leg.
- **Only confirmed legs** count (`operator_tx IS NOT NULL`): a bet the operator refused moved no
  money.
- **Rollbacks are attributed to what they cancel**: a rolled-back bet reduces the amount staked, a
  rolled-back win reduces the amount paid out.
- Games with nothing staked in the window are not touched: they keep their previous value. A game
  that has never been measured has no RTP at all, and `Game.rtp` is absent in `ListCasino` - which
  is not the same as 0.

The whole calculation is one SQL `UPDATE` in Postgres; no spins are loaded into the process. The
result is written to `casino_games.rtp` (`NUMERIC(6,3)`).

Sportsbook bets are not part of it.

## Window and schedule

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | required | the database |
| `RTP_WINDOW_HOURS` | `24` | window length in hours |

Run it on a schedule whose interval equals the window - daily with the default - so that
consecutive runs cover the stream of rounds without gaps and without counting a round twice. If you
change the schedule, change `RTP_WINDOW_HOURS` with it. The schedule lives outside the binary: the
compose `rtp` service sleeps 24 hours and then runs it in a loop; in Kubernetes use a CronJob.

The job logs `rtp.started` (with `window_hours`) and `rtp.finished` (with `games`, the number of
games updated). Zero updated games is not an error: there may have been no bets.

## Caveats

- **It is the observed figure, not the vendor's theoretical RTP.** Over a day, a game with few
  rounds can show almost any number; treat low-volume values with care.
- **Each run replaces the value** with the figure for its own window; it is not a running average.
- **Free rounds raise it.** Wins of free rounds are counted as payouts, while their stakes are
  usually zero and produce no bet leg.
- **Late legs.** A leg booked after the run that covered its round's start is not counted by the
  next run either, because the window is applied to the round's start. Long-running rounds are
  slightly under-represented.
- **Scale of the column.** `NUMERIC(6,3)` holds values up to `999.999`, that is, a game that paid
  out less than ten times its stakes. Because the calculation is a single statement, a window in
  which some game paid out ten times its stakes or more (for example a big free-round win against
  tiny real stakes) would overflow the column and fail the whole run.
- **Schedule drift.** The window is measured back from the moment the job runs; runs that start
  late or early leave small gaps or overlaps.
