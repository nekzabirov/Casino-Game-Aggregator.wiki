# Configuration

gamehub has two kinds of configuration, and they are kept strictly apart:

- **Platform settings** - addresses, ports, pool size, storage - come from environment variables.
- **Vendor credentials and settings** live in the database, in the `partners.config` JSONB
  column, never in env vars or code. A second account of a vendor is a new row, not a release.

Operators are rows in `operators`. There is no admin API: everything below is edited with SQL.

## Environment variables

### Server (`gamehub`)

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | required | Postgres connection string, e.g. `postgres://user:pass@host:5432/gamehub`. The server exits if it is not set. |
| `REDIS_URL` | required | Redis connection string, e.g. `redis://host:6379`. The server exits if it is not set. |
| `GRPC_PORT` | `9090` | Port of the operator gRPC listener (`GatewayService`, `GameService`, `ProviderService`). A bare port number, bound on `0.0.0.0`. |
| `HTTP_PORT` | `8080` | Port of the vendor webhook HTTP listener and of `/__health`. Bound on `0.0.0.0`. |
| `METRICS_PORT` | `9464` | Port of the Prometheus `/metrics` listener. Bound on `0.0.0.0`. |
| `DATABASE_MAX_CONNECTIONS` | `20` | Maximum Postgres pool size of one server process. Values that are not a positive integer fall back to the default. |
| `CURRENCY_GRPC_URL` | unset | Optional. Full URL, with scheme, of an external gRPC service implementing `currency.v1` ([proto/currency/v1/currency.proto](https://github.com/nekzabirov/Casino-Game-Aggregator/blob/main/proto/currency/v1/currency.proto)). `https://` enables TLS. See [Unit scale](#unit-scale). |
| `PROXY_BASE_DOMAIN` | unset | Optional. Enables the launch proxy for partners with `is_proxy = true`. See [Launch proxy](#launch-proxy). |
| `S3_ENDPOINT` | empty | S3-compatible endpoint for catalog images. Empty means the regional AWS endpoint `https://s3.<region>.amazonaws.com`. |
| `S3_REGION` | unset | Region of the bucket. |
| `S3_BUCKET` | unset | Bucket the catalog images are written to. |
| `S3_ACCESS_KEY` | unset | Access key. |
| `S3_SECRET_KEY` | unset | Secret key. |
| `OPERATOR` | `aggregator` | Value of the `env` field in every log line. |
| `RUST_LOG` | `info,gamehub=info` | Log filter (`tracing` `EnvFilter` syntax). |

Port variables that do not parse as a port silently fall back to their defaults.

**Image storage.** `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY` and `S3_SECRET_KEY` must all be set
(non-empty) for image uploads to work. If any is missing the server still starts, logs
`storage.not_configured`, and `GameService/UpdateImage` and `ProviderService/UpdateImage` answer
`UNAVAILABLE`. A `*.amazonaws.com` endpoint is addressed virtual-host style
(`<bucket>.s3.<region>.amazonaws.com`); any other endpoint (MinIO, LocalStack and similar) is
addressed path style (`<endpoint>/<bucket>/<key>`). Nothing else in the hub depends on the bucket.

### `migrate`

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | required | Database to migrate. |
| `OPERATOR`, `RUST_LOG` | as above | Logging. |

### `sync`

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | required | Database to write the catalog to. |
| `PARTNER` | empty | Optional. The `identity` of one partner row; only that partner is synced. It must be an enabled `CASINO` partner, otherwise the job exits with `no active casino partner named <PARTNER>`. Empty means every enabled casino partner. |
| `OPERATOR`, `RUST_LOG` | as above | Logging. |

### `rtp`

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | required | Database to recalculate in. |
| `RTP_WINDOW_HOURS` | `24` | Recalculation window in hours. Keep it equal to the interval between runs. See [RTP](RTP). |
| `OPERATOR`, `RUST_LOG` | as above | Logging. |

### Unit scale

Inside the hub every amount is an `i64` in **nano** units; vendor amounts are converted at the edge.
The number of storage units in one major unit (the "unit scale") defaults to `1_000_000_000`.

When `CURRENCY_GRPC_URL` is set, the server asks the currency service for the scale at startup
(`ConvertToUnits` with amount `1.0` and currency `EUR`) and again every 5 minutes. Only the scale
crosses the network, never an amount, so no callback waits on the currency service. If the URL is
unset, unreachable or answers a non-positive number, the server keeps running on the current
scale and logs a warning (`currency.default_scale`, `currency.scale_failed` or
`currency.scale_rejected`).

### Launch proxy

When `PROXY_BASE_DOMAIN` is set (for example `proxy.example.com`) and the serving partner has
`is_proxy = true`, the launch and demo URLs returned to the operator are rewritten to go through a
proxy instead of the vendor host. The vendor host is encoded as a single DNS label in front of the
proxy domain (`-` becomes `--`, then `.` becomes `-`); path and query are kept as they are:

```
https://api-eu1.vendor-games.example/launch?t=1
  -> https://api--eu1-vendor--games-example.proxy.example.com/launch?t=1
```

A URL that is not `https://`, or whose host has a port or user info, is returned unchanged. The
proxy itself is not part of this repository: any reverse proxy that decodes the host label the same
way will do. Without `PROXY_BASE_DOMAIN`, `is_proxy` has no effect.

## The `operators` row

| Column | Meaning |
|---|---|
| `identity` | The operator's name, sent by it in `x-operator-id`. Keep it free of dashes: the hub names players to vendors as `<operator>-<player_id>` and splits at the first dash. |
| `secret` | The shared secret, sent in `x-operator-key` in both directions. Compared in constant time. |
| `webhook_url` | Full URI of the operator's `WebhookService`, e.g. `https://wallet.example.com:443`. `https://` enables TLS. |
| `enable` | `false` makes the operator indistinguishable from a nonexistent one. |

The server caches `operators` and `partners` rows in memory for 5 seconds, so a disabled operator,
a rotated secret or a new `webhook_url` reaches every replica within that time.

## The `partners` row

| Column | Meaning |
|---|---|
| `identity` | The row's name. The vendor's callback URL is `/webhook/<identity>`. |
| `integration` | Which compiled-in protocol serves the row. See [Providers](Providers). |
| `type` | `CASINO` (default) or `SPORTBOOK`. Only casino partners are synced. |
| `name` | Display name. |
| `config` | JSONB with the vendor credentials and settings (below). |
| `priority` | Default `100`; lower is preferred when several partners carry a provider. See [Catalog Sync](Catalog-Sync). |
| `is_proxy` | Send launch URLs through the launch proxy (needs `PROXY_BASE_DOMAIN`). |
| `enable` | `false` stops serving launches and callbacks for the row. |

A sportsbook partner is attached to an operator with one `sportbook_connects` row
(`operator_identity`, `partner_identity`, `enable`); an operator has at most one.

## Partner configuration

`partners.config` is a JSON object. Scalar numbers and booleans are read as their text, so
`{"casinoId": 4242}` and `{"casinoId": "4242"}` read the same; empty strings count as missing.
A required key that is missing fails the call with a configuration error naming the key.

### Keys read by the hub for every partner

| Key | Type | Meaning |
|---|---|---|
| `allowIps` | array of strings | Optional IP allowlist for webhooks. When non-empty, a callback whose client address (the **last** element of `X-Forwarded-For`) is not listed is answered `403` before the signature is checked. Empty or absent: no check. |
| `providerAliases` | object | Optional manual provider mapping used by `sync`, e.g. `{"egt": "amusnet"}`: the vendor's provider slug on the left, the hub's provider identity on the right. See [Catalog Sync](Catalog-Sync). |

### OneGameHub (`ONEGAMEHUB`)

| Key | Required | Meaning |
|---|---|---|
| `gateway` | yes | API host; requests go to `https://<gateway>/integrations/<partner>/rpc`. |
| `partner` | yes | Partner path segment in that URL. |
| `secret` | yes | API secret, sent as a query parameter. |

### GamingFlow (`GAMINGFLOW`)

| Key | Required | Default | Meaning |
|---|---|---|---|
| `apiUrl` | yes | | JSON-RPC endpoint. |
| `keyId` | yes | | Key id in the `X-Signature` header (outgoing and incoming). |
| `keyValue` | yes | | HMAC-SHA256 secret (outgoing and incoming). |
| `casinoId` | yes | | Casino id, sent and checked as `X-Subject: casino:<id>`. |
| `baseHost` | no | | When set, sent as `BaseHost` and the launch URL becomes `https://<sessionId>.<baseHost>/`. |
| `staticHost` | no | | Sent as `StaticHost`. |
| `restorePolicy` | no | `Restore` | Session restore policy sent on launch. |
| `demoStartBalance` | no | `10000` | Demo wallet start balance, in minor units. |
| `bankGroupPrefix` | no | | Bank group id is `<prefix>_<CURRENCY>`, or just `<CURRENCY>` without a prefix. |

### Gambutsoft (`GAMBUTSOFT`)

| Key | Required | Default | Meaning |
|---|---|---|---|
| `officeApiUrl` | for catalog | | Office API base URL (catalog). |
| `login` | for catalog | | Office API login. |
| `password` | for catalog | | Office API password. |
| `userId` | for launch | user id from the login response (catalog only) | Account user id. |
| `catalogCurrencies` | no | currencies from the login response | Currencies whose game lists are fetched. |
| `clientApiUrl` | for launch | | Client API base URL (launch and demo). |
| `secretKey` | for launch and webhooks | | HMAC-SHA256 key for `X-Signature` on launches and on callbacks. |
| `callbackUrl` | no | | Callback URL sent with each real launch. |
| `demoLogin` | no | `guest_demo_player` | Player login used for demo launches. |
| `exitUrl` | no | empty | Used only when the launch has no lobby URL. |
| `language` | no | `en` | Used only when the launch has no locale. |

### Skyline (`SKYLINE`)

| Key | Required | Default | Meaning |
|---|---|---|---|
| `apiUrl` | yes | | The single API endpoint. |
| `apiKey` | yes | | Sent as `apikey` inside every message. |
| `jwtSecret` | yes | | HS256 secret for requests, responses and incoming callbacks. |
| `casino` | for launch and grants | | Casino id. |
| `providerName` | no | `Skyline` | Provider name for the catalog (the feed has none). |
| `bonusDescription` | no | `Free rounds` | Description sent with a free-round grant. |
| `cashierUrl` | no | the lobby URL | Cashier URL sent on launch. |
| `defaultPlayerIp` | no | `127.0.0.1` | Player IP sent on launch. |
| `defaultCountry` | no | `UA` | Player country sent on launch. |

### Pragmatic Play (`PRAGMATIC`)

| Key | Required | Meaning |
|---|---|---|
| `secureLogin` | yes | Account login, sent with every outgoing call. |
| `secretKey` | yes | Secret for the outgoing MD5 `hash`. |
| `gatewayUrl` | yes | API host without a scheme; `https://` is prepended. |

### PatePlay (`PATEPLAY`)

| Key | Required | Meaning |
|---|---|---|
| `gameLaunchUrl` | yes | Host (no scheme) of the real-money launch page. |
| `gameDemoLaunchUrl` | yes | Host (no scheme) of the demo launch page. |
| `siteCode` | yes | Site code, sent in launch URLs and grants. |
| `gatewayUrl` | yes | Host (no scheme) of the bonus API. |
| `gatewayApiKey` | yes | Sent in the `x-api-key` header. |
| `gatewayApiSecret` | yes | HMAC-SHA256 key for the `x-api-hmac` header. |

### 01.tech Casino (`01TECHCASINO`)

| Key | Required | Default | Meaning |
|---|---|---|---|
| `apiUrl` | yes | | Base URL of the vendor's Twirp API. |
| `authToken` | yes | | HMAC-SHA256 key, used for `X-REQUEST-SIGN` in both directions. |
| `casinoId` | yes | | Casino id at the vendor. Also checked on incoming `Freespins/Issue` when set. |
| `playerIp` | no | `127.0.0.1` | Player IP sent on launch. |
| `playerCountry` | no | `UA` | Country sent when the player profile has none. |
| `jurisdiction` | no | omitted | Licence id the session runs under. |
| `lobbyUrl` | no | empty | Return URL when the launch names no lobby. |
| `depositUrl` | no | the lobby | Cashier URL. |
| `currencies` | no | no check | Array of currencies served through this account. When non-empty, a callback in any other currency is refused. |

### 01.tech Sportsbook (`01TECHSPORT`, type `SPORTBOOK`)

| Key | Required | Meaning |
|---|---|---|
| `partnerId` | yes | Returned to the frontend for the vendor SDK; when set, also checked against `partnerId` in callbacks. |
| `apiUrl` | yes | Returned to the frontend for the vendor SDK. |
| `secretKeys` / `secretKey` | yes (one of them) | Keys for the incoming `betting-signature` HMAC. `secretKeys` is an array, so a key can be rotated with two active at once. |
| `bettingApiUrl` | for freebets | Base URL of the vendor's freebet API. |
| `apiKey` | for freebets | Bearer token for the freebet API. |
| `freebetCampaignId` | for freebets without a campaign | Integer campaign id used when `CreateFreebet` names none. |

What each integration does with these settings is on [Providers](Providers).
