# new-api deploy

Deploy for Belmo (Docker, GitHub repo root Dockerfile).

- Image: `calciumion/new-api:v1.0.0-rc.52` (QuantumNous/new-api release 2026-11-27, verified via GitHub API)
- Port: 3000 (EXPOSE 3000, Belmo routes HTTPS to it)
- Database: SQLite in `/data` (container disk on Belmo Starter; migrate to external Postgres via SQL_DSN later for durability)
- Env vars to set in Belmo dashboard (NOT in this repo):
  - TZ=Asia/Shanghai
  - SESSION_SECRET=<generated, in goal hidden_files>
  - CRYPTO_SECRET=<generated, in goal hidden_files>
  - MEMORY_CACHE_ENABLED=true
  - SYNC_FREQUENCY=60
  - BATCH_UPDATE_ENABLED=true
  - STREAMING_TIMEOUT=120
  - ERROR_LOG_ENABLED=true
- Default admin after first start: root / 123456 — change immediately.
