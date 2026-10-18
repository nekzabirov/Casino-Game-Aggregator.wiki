# Deployment

One Docker image carries all four binaries. You run the server as a long-lived service, `migrate`
as a one-off job before each rollout, and `sync` and `rtp` as scheduled jobs.

## The image

Built by the [Dockerfile](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/Dockerfile) in two
stages: `rust:1.88-slim-bookworm` with `protobuf-compiler` builds the release binaries
(`cargo build --release --locked --bins`), and `debian:bookworm-slim` with `ca-certificates` runs
them.

```bash
docker build -t gamehub .
```

| Binary | Path | Role |
|---|---|---|
| `gamehub` | `/usr/local/bin/gamehub` | the server (default `CMD`) |
| `migrate` | `/usr/local/bin/migrate` | applies the schema migrations and exits |
| `sync` | `/usr/local/bin/sync` | catalog sync from the enabled casino partners, then exits |
| `rtp` | `/usr/local/bin/rtp` | RTP recalculation over a window, then exits |

- Runs as the non-root user `gamehub` (uid `10001`).
- Exposes `9090` (gRPC), `8080` (HTTP webhooks and health) and `9464` (metrics).
- Migrations are embedded into the binaries at compile time; the image needs no SQL files.
- The release profile uses fat LTO and one codegen unit, so the build is slow and the binaries are
  fast. `panic` stays `unwind`.

All environment variables are listed on [Configuration](Configuration).

## Run order

1. **`migrate`** - once per rollout, before the new server starts. It uses `sqlx` migrations:
   versioned files, checksums, a table of applied migrations and a Postgres advisory lock, so two
   concurrent runs do not race. A migration file changed after it was applied fails the run. The
   server never migrates itself: a schema applied by the application cannot be rolled back with
   the image, and several replicas would apply it out of step.
2. **`gamehub`** - the server, as many replicas as you need. It is stateless; shared state is in
   Postgres and Redis.
3. **`sync`** - on a schedule, for example every 7 days, and by hand when a new partner is added
   (`PARTNER=<identity>`). Apart from a database it cannot reach, it exits non-zero only when every
   attempted partner failed or when `PARTNER` names no enabled casino partner. See
   [Catalog Sync](Catalog-Sync).
4. **`rtp`** - on a schedule, for example daily, with `RTP_WINDOW_HOURS` equal to the interval.
   See [RTP](RTP).

The schedules are deliberately not inside the binaries: changing one must not require a release.
[docker-compose.yml](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/docker-compose.yml) runs them
as shell loops; in Kubernetes they are a Job and two CronJobs.

## Kubernetes notes

- **Two entry points, two rules.** The gRPC port takes operator traffic from inside your
  perimeter; the HTTP port takes vendor callbacks from the internet. Expose them through separate
  Services / load balancer rules. Keep the gRPC port private.
- **Health checks.** Use `GET /__health` on the HTTP port for liveness and readiness. It answers
  `200 ok` while the HTTP listener is up; it does not probe Postgres or Redis. If either listener
  fails, the process exits, so a restart policy covers the rest.
- **Graceful shutdown.** On `SIGTERM` (or Ctrl-C) both listeners stop accepting new connections
  and wait for in-flight calls to finish: a vendor callback cut off mid-flight is a money movement
  whose outcome the vendor never learns. Give the pod a termination grace period longer than the
  longest call; the server caps an operator call at 60 seconds.
- **Client addresses.** If a partner uses `allowIps`, the load balancer in front of the HTTP port
  must append the real client address to `X-Forwarded-For`: the hub trusts the **last** element.
- **Metrics.** Scrape `/metrics` on the metrics port (`METRICS_PORT`, default `9464`). It is a
  separate port so it is never published with the webhook port. A metrics listener that fails to
  bind is logged and does not stop the server.
- **Jobs.** `migrate` as a Job (or an init step) that must succeed before the rollout; `sync` and
  `rtp` as CronJobs. `sync` exits `0` when at least one partner synced, so one vendor under
  maintenance does not mark the CronJob as failed.
- **Secrets.** Pass `DATABASE_URL`, `REDIS_URL` and `S3_*` from your secret store. Vendor
  credentials are in the database, not in the environment.

## TLS

The server's gRPC listener is **plaintext HTTP/2** (h2c), and the HTTP listener is plain HTTP. Code
in `main.rs` configures no server TLS. Terminate TLS in front of the hub - at the load balancer,
the ingress or a sidecar - and forward HTTP/2 to the gRPC port.

Outgoing connections do use TLS: the operator wallet client and the currency client enable TLS
whenever the URL scheme is `https://` (system and bundled root certificates), and vendor calls go
over HTTPS.

## Database sizing

| Process | Pool size |
|---|---|
| `gamehub` | `DATABASE_MAX_CONNECTIONS`, default 20 per replica |
| `sync` | 5 |
| `rtp` | 2 |
| `migrate` | 1 |

The sum over all server replicas plus the jobs that can run at the same time must fit into
Postgres `max_connections`, with room for anything else that connects. Other pool settings are
fixed in code: at least 2 idle connections kept warm, a 5-second wait for a free connection
(after that the call is answered "busy" instead of queueing past the vendor's timeout), idle
connections closed after 5 minutes and every connection recycled after 30 minutes.

Watch `db_pool_connections_active` against `db_pool_connections_max`: a pool at its limit is the
first sign of saturation.

## Metrics

Exposed in Prometheus text format on `/metrics`:

| Metric | Type | Labels |
|---|---|---|
| `grpc_server_processing_duration_seconds` | histogram | `service`, `method`, `statusCode` |
| `gamehub_vendor_request_seconds` | histogram | `partner` (integration), `outcome` (HTTP status class or `transport`) |
| `gamehub_webhooks_total` | counter | `partner` (row identity), `call`, `outcome` |
| `gamehub_player_lock_timeouts_total` | counter | - |
| `gamehub_operator_wallet_seconds` | histogram | `rpc`, `outcome` |
| `db_pool_connections_active`, `_idle`, `_max` | gauge | - |

Process metrics (CPU, memory, file descriptors) are exported as well. Histogram buckets are
`0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10, 30` seconds. Metric names and log `event`
values are part of the operational contract and are not renamed.

## Logs

Every binary writes one JSON object per line to stdout with `ts`, `level`, `service` (`gamehub`,
`gamehub-migrate`, `gamehub-sync`, `gamehub-rtp`), `env` (from `OPERATOR`), `msg`, `logger`, a
stable `event` name and the call's fields, including `traceId` when the caller sent
`x-request-id`. Filter with `RUST_LOG`.
