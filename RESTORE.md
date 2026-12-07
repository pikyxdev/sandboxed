# pgrust + pgvector on z.ai hosting — Full Work Archive
Exported: 2026-12-08 (session web-9f8e9f21, continuation of zai_export_2026-12-07)

This archive contains ALL custom work from the pgrust/pgvector-on-z.ai-hosting
project. Unpack it in a fresh sandbox under /home/z/my-project/ to resume.

## 1. Layout

```
RESTORE.md                  <- this file
rtunnel/                    <- Rust 2024-edition chisel-style tunnel (SOURCE)
  src/{main,server,client,frame}.rs
  Cargo.toml, Cargo.lock
bin/rtunnel                 <- prebuilt 2.3MB release binary (glibc <= 2.34, runs on z.ai Debian 12)
  rtunnel-linux-amd64       <- same, kept name for clarity
scripts/                    <- all build/test/bench scripts (see §4)
context/                    <- previous-session context export + reasoning/texts/tools dumps
  zai_export_2026-12-07.json  <- MANDATORY first read to restore full context
pg15-bookworm/              <- PostgreSQL 15.18 bookworm root tree (classic pgvector base)
pgvector-c/                 <- deploy stage for pgvector-classic-11wl.zai-ai.site
  .zcode-site/stage/          <- pgroot bundle + server.js + start.sh
  .zcode-site.json            <- siteId 2129970784110669824 / pgvector-classic-11wl
platform-probe/             <- deploy stage for platform-probe-b19o.zai-ai.site (WS echo verified)
  .zcode-site.json            <- siteId 2129964017876369408 / platform-probe-b19o
pgrust-fullstack/           <- pgrust (Rust PostgreSQL) full-stack artifact (doctor.sh 6/6, fc-sim PASS)
  pg/                          <- split pgrust binary parts + pg libs
  server.js, package.json
pgrust-poc/                 <- pgrust proof-of-concept (split binary + first boot experiments)
pglite-poc/, pglite-test/   <- PGlite WASM single-process variant (verified locally, not deployed)
repos/zai-hosting-patcher/  <- hosting contract repo (doctor.sh / fc-sim)
report-body.pdf             <- research report body (12 pages)
report-cover.pdf, report-cover.html
.env                        <- DATABASE_URL (empty)
upload/                     <- user uploads
```

## 2. Live deployments (z.ai hosting / zai-ai.site, free plan = 3 sites, ALL USED)

| Site | URL | Stack |
|---|---|---|
| pgrust-pgvector-6drl | https://pgrust-pgvector-6drl.zai-ai.site | pgrust (Rust PG 18.6-compat) + pgvector 0.8.5, exact KNN OK, no HNSW INSERT |
| pgvector-classic-11wl | https://pgvector-classic-11wl.zai-ai.site | PostgreSQL 15.18 + pgvector 0.8.7, HNSW fully working |
| platform-probe-b19o | https://platform-probe-b19o.zai-ai.site | platform probe; /ws/echo WebSocket echo (verified through ingress: upgrade 143ms, 1MB echo 86ms, idle 95s+ alive) |

Platform intel (measured): Alibaba FC cn-hongkong (prod-zsprobe-...cn-hongkong-vpc.fcapp.run),
Kata container, root, Debian 12, glibc 2.36, 1GB RAM, 25MB/file upload limit,
/data ephemeral (reset on redeploy), outbound open, VPC internal (internal-api.z.ai -> 172.25.x) works,
background daemons survive 25min+, WebSocket works through ingress (TLS at edge).

## 3. Where we left off (resume plan)

DONE this session:
- WebSocket gate through ingress: PASS (see platform-probe)
- rtunnel v1.0.0 built from scratch, local suite 14/14 PASS:
  psql + pgvector KNN + INSERT through tunnel, wrong-token rejected,
  disallowed target refused, latency +0.08ms p50 (0.051 -> 0.127ms),
  throughput 24MB/s (vs 37MB/s direct)

NEXT (in order):
1. Download chisel v1.13.0 (linux amd64) -> local head-to-head bench vs rtunnel
2. Rebuild pgvector-c stage: PG on 127.0.0.1:55433, server.js on 8100,
   rtunnel server on :3000 (proxy /api/* to 8100, /tunnel WS, /healthz),
   deploy via web IDE, verify tunnel + API through real ingress
3. Chisel-through-ingress comparison deploy
4. Redeploy platform-probe as app-side instance: rtunnel client daemon
   + bench harness (tunnel RTT vs HTTPS-API RTT vs aitun, z.ai -> z.ai)
5. aitun (token in context/zai_export_2026-12-07.json — never print it)
   + cloudflared quick-tunnel comparison
6. Upgrade pgrust-fullstack (tunnel client integration + docs),
   package pgrust-fullstack.zip + full archive
7. Tunneling research report PDF (comparison matrix, latency, recommendations)

## 4. Key scripts

- scripts/test-rtunnel-local.sh        14-test end-to-end suite (boots PG 15 + pgvector, runs tunnel)
- scripts/assemble-pgvector-c.sh       rebuilds pgvector-c/.zcode-site/stage from pg15-bookworm
- scripts/fetch-bookworm-pg15.sh       re-fetch PG15 debs (only if pg15-bookworm/ missing)
- scripts/pg15-lib-closure.sh          lib closure for vector.so glibc shim
- scripts/bench-pg.js                  psql latency bench (p50/p95)
- scripts/bench-throughput.js          result-set throughput bench (MB/s)
- scripts/pgrust-local-test.sh         pgrust local boot test
- scripts/pgrust-hnsw-hypothesis.sh    proves pgrust beta HNSW INSERT limitation

## 5. Excluded from this archive (re-fetchable)

| Excluded | How to restore |
|---|---|
| node_modules/ (all dirs) | cd <dir> && npm install (package.json + package-lock.json kept) |
| rtunnel/target/ (205MB build cache) | cd rtunnel && cargo build --release (binary already in bin/) |
| toolchain/ (rustup 722MB) | rustup-init; default toolchain 1.100.1 (rtunnel needs >= 1.85, edition 2024) |
| repos/pgrust, repos/pgrust-dist, repos/pgvector | git clone https://github.com/malisper/pgrust ; releases on its GitHub; git clone https://github.com/pgvector/pgvector |
| .git (sandbox auto-snapshots) | not needed; working tree = latest state |

## 6. Notes

- rtunnel server contract: GET / (status JSON), GET /healthz, GET /tunnel
  (WebSocket, Bearer token, constant-time compare, target allowlist),
  all other paths reverse-proxied (so an existing API stays on the same port).
- rtunnel client: local TCP listener -> streams multiplexed over one WS,
  app-level PING/PONG 15s, reconnect w/ backoff, OPEN retry (DB boot race).
- chisel through z.ai ingress must use path /tunnel? chisel uses its own
  WS path scheme — if chisel cannot do path-based routing through the single
  port, that is a point for rtunnel (this was the next experiment).
- 25MB/file limit: pgrust binary split in 3 parts, re-joined at boot (see
  pgrust-fullstack/pg/ and pgrust-poc/).
- Classic PG runs as nobody via setpriv (Kata container starts as root).
```
