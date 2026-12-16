# OpenViking Shared Memory + Hermes→Codex/Kiro Delegation — Implementation Plan

> SUPERSEDED by `2026-12-16_132000-openviking-memhub-shared-memory.md` (rev 2: memhub hostname, Cloudflare embeddings, /data, Docker analysis, OCI backup).

Supersedes the earlier single-agent plan (same file). Nothing executed yet; this is the plan for review.

## 0. Goal & success criteria

1. Hermes (default profile, VPS) can delegate coding tasks to Codex CLI and Kiro CLI and review their output, with rules/approval living in Hermes.
2. Hermes, Codex and Kiro all read/write **one shared memory** (OpenViking server on this VPS).
3. OpenViking is reachable from outside via **Cloudflare Tunnel** (no Tailscale, no new inbound firewall ports), protecting memory access with API-key auth.
4. Later: the same test set replayed against Hindsight so RAG (OpenViking) vs graph-style memory (Hindsight) can be compared on recall/multi-hop/staleness/latency.

Success for this round: a fact written from Hermes is found by a fresh Codex task and by a Kiro headless run, and vice versa; unauthenticated requests through the tunnel get 401.

## 1. Verified environment (read-only checks, 2026-12-16)

| Item | State |
|---|---|
| Hermes | v1.0.4, `~/.hermes/hermes-agent`, Python 3.14.9; `memory.provider` unset (built-in only); user unit `hermes-gateway.service` active (pid 2355459, listens 127.0.0.1:9120); desktop `hermes serve --isolated` pid 1448011 has a pending manual-restart reminder |
| Plugin catalog | `openviking` 3.0.2 (community, pinned `69cfdc1d`), NOT installed; installs Node bridge `@openviking/hermes-plugin` 3.0.2 (needs Node ≥ 22.19) and adds `mcp_servers.openviking` |
| OpenViking server | none installed (`openviking-server`/`ov` absent), `~/.openviking` absent, ports 1933/1934+ free |
| Agents | `codex`, `kiro`, `kiro-cli`, `claude`, `opencode` **not installed** on VPS (`~/.codex`, `~/.kiro` absent) |
| Tunnel | `cloudflared` `/home/hermes/.local/bin/cloudflared`, user unit `cloudflared-hermes.service` active, tunnel `7427a197-9c90-43aa-8db5-da5a7a87b732`, config `~/.cloudflared/config.yml`: only ingress `hermes.shareasoneapp.com → http://127.0.0.1:9120`, catch-all 404. `cert.pem` present (`cloudflared tunnel route dns` usable) |
| Runtime | aarch64 Oracle Linux 9, 10 Gi RAM (7.5 avail), `/` 71% used (13 GB free), Python 3.14.9, `uv` at `~/.hermes/bin/uv`, Node v24.18.0/npm 12.0.2 (nvm); no sudo; `hermes` not in `docker` group (socket root:docker; docker usable only by `zsmile`) |
| LLM keys (names only) | `DEEPSEEK_API_KEY`, `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `AEROLINK_API_KEY`, …; `model.default=deepseek-v4-flash` via `https://api.deepseek.com` (static key) |
| OpenViking integration map (docs, main) | **Hermes** → shared-flow provider (plugin 3.0.2: Node bridge + HTTP MCP). **Codex** → OpenViking Codex plugin (Codex ≥ 0.130, `plugin_hooks = true`; SessionEnd needs ≥ 0.145; `codex plugin marketplace add volcengine/OpenViking` + `codex plugin add openviking-memory@openviking`). **Kiro** → no official integration; MCP client only (`/mcp`, Streamable HTTP, `Authorization: Bearer <key>`) or stdio proxy |
| Auth modes (docs) | `api_key` (root key + per-user ADMIN/USER keys; recommended), `trusted` (identity headers + root_api_key; docs: do NOT expose directly to callers who can set headers), `dev` (no auth), `oidc`, `ldap`. Public-access guide: configure `api_key` before exposing a proxy; `/health` is unauthenticated |
| Kiro config paths (docs/third-party) | global `~/.kiro/settings/mcp.json` (same file pattern as project `.kiro/settings/mcp.json`), steering `~/.kiro/steering/*.md`, headless `kiro-cli chat --no-interactive` + `--require-mcp-startup` |

## 2. Architecture

```
                    PC / phone / other machines
                              │ HTTPS
                   https://viking.shareasoneapp.com  (Cloudflare Tunnel, existing tunnel extended)
                              │
                 ┌────────────┴─────────────┐
                 │  OpenViking server        │  127.0.0.1:1933  (systemd --user unit)
                 │  auth_mode: api_key       │  root key (admin only) + user key (tenant)
                 │  embed: local bge-small-zh-v1.5-f16 (512d, llama-cpp-python)
                 │  vlm:  openai-compatible deepseek-v4-flash @ api.deepseek.com
                 │  data: ~/openviking/data  |  studio: /studio (gate or block)
                 └──────┬───────────┬────────┴───────────┬───────────────┘
             loopback http://127.0.0.1:1933         loopback / localhost
                       │                       │                       │
               Hermes (provider 3.0.2)   Codex CLI + OV plugin   Kiro CLI (MCP only)
               Node bridge + MCP tools    hooks + MCP tools      ~/.kiro/settings/mcp.json
               (trust: full on loopback)  (Codex plugin flow)     + steering rules
                       │
             Hermes delegates via terminal:
               codex exec / codex … (read-only first)
               kiro-cli chat --no-interactive (read-only first)
```

Sharing model: one OpenViking **account + user (one shared user key)** across all three agents → same `viking://user/<user>/memories/` tree; Hermes `recall_scope: shared` (default when unset in 3.0.2); per-agent peer/actor ids only for attribution. Hermes and Codex on the VPS connect to `http://127.0.0.1:1933`; remote clients (desktop Codex/Kiro or PC) use the tunnel URL.

## 3. Key design decisions

**D1. Standalone OpenViking server, not Hermes Quick Local.** Quick Local is private to a Hermes profile: `auth_mode: trusted`, root key in that profile's `.env`, data/config under `$HERMES_HOME/openviking/`, ports 1934–1953. OpenViking's docs state `trusted` mode must not be exposed to callers that can set identity headers, and require `api_key` mode before a tunnel. So: own server (venv under `~/openviking`, port 1933, `auth_mode: api_key`, systemd user unit `openviking-server.service`) configured with the same models Quick Local would pick:
- embedding: local `bge-small-zh-v1.5-f16`, dim 512 (`openviking[local-embed]>=0.5,<0.6` + pinned `llama-cpp-python==0.3.30` aarch64 wheel, ~46 MiB model)
- vlm: `{provider: "openai", model: "deepseek-v4-flash", api_base: "https://api.deepseek.com", api_key: <DEEPSEEK_API_KEY>, temperature: 0.0, max_retries: 2}`
- auth: `{auth_mode: "api_key", root_api_key: <generated>}`; root key → create account + admin user via Admin API, get user key; all 3 agents use that user key; root key never leaves the server config/backup.

**D2. Tunnel: extend the existing `cloudflared-hermes` tunnel.** Add ingress `viking.shareasoneapp.com → http://127.0.0.1:1933`, run `cloudflared tunnel route dns 7427a197-9c90-43aa-8db5-da5a7a87b732 viking.shareasoneapp.com`, restart the user unit. Server stays on 127.0.0.1 only (no firewall change, no inbound port). Set `OPENVIKING_PUBLIC_BASE_URL=https://viking.shareasoneapp.com` in the server env (MCP upload URLs / OAuth metadata). Decide whether to block `/studio` via Cloudflare WAF/rule in Phase 3. Restarting cloudflared briefly interrupts hermes.shareasoneapp.com (seconds).

**D3. Kiro via MCP + steering.** Kiro is not in OpenViking's integration list. Configure `~/.kiro/settings/mcp.json` with the OpenViking MCP server: remote URL + `X-API-Key`/`Authorization` header if the installed Kiro build supports remote MCP; otherwise stdio proxy (OpenViking Agent Plugins package or `npx mcp-remote`). Add `~/.kiro/steering/openviking.md` with recall/retain rules (search before answering about user/project history; remember durable facts; never store secrets). Kiro has no hooks → recall/capture is model-driven (manual tool calls).

**D4. Codex via OpenViking Codex plugin.** Install Codex CLI first; needs a recent Codex (≥ 0.130 for plugin, ≥ 0.145 for SessionEnd commit) with `plugin_hooks = true`; trust the OpenViking hooks at first launch; enable `memory.session_auto_commit.enabled: true` server-side so idle commits cover missing SessionEnd. Verify `codex --version` and plugin subcommands before committing; fallback is Codex MCP-only (`[mcp_servers.openviking] url=.../mcp`).

**D5. Delegation & isolation (article 1 adapted).**
- Hermes default profile remains orchestrator; add two skills (`codex-delegate`, `kiro-delegate`) wrapping headless invocation (`codex exec …`, `kiro-cli chat --no-interactive …`), read-only-first verification, explicit approval steps (build/check ok; browser test / push / PR / merge separately approved; human merges).
- Docker isolation for delegated agents is blocked today (`hermes` not in `docker` group). Options: user runs `sudo usermod -aG docker hermes` (+ re-login) to get `docker run` with `/workspace` + `/root` (tool state) mounts and Codex seccomp profile, or start without Docker using Codex's own Linux sandbox. Decision in Phase 0.
- A separate `coder` Hermes profile is optional; if used it needs the same OpenViking provider config so memory stays shared.

**D6. Evaluation set for OpenViking vs Hindsight (Phase 7)** — one corpus, run against each system:
- ~40 facts zh/en: single-hop facts, temporal updates (old fact superseded), multi-hop relations (X at Y; Y partner Z), preferences, near-duplicates/conflicts.
- 20 queries with ground truth; metrics: hit@5, exact answer correctness, stale-fact handling, latency p50/p95, injected tokens, manual `remember` calls needed, cross-agent visibility.
- Corpus + results under `contexts/survey_sessions/openviking_vs_hindsight/`. Hindsight later: one fixed bank, same tunnel pattern (no Tailscale), never `docker compose down -v`.

## 4. Paths that will change

| Path | Change |
|---|---|
| `~/openviking/venv` + `~/.local/bin/openviking-server`, `ov` | New server runtime: Python 3.13 venv, `openviking[local-embed]` 0.5.x, pinned llama-cpp-python wheel |
| `~/.openviking/ov.conf` (0600) | `server` (127.0.0.1:1933, `auth_mode: api_key`, `root_api_key`), `storage.workspace`, `embedding.dense` local, `vlm` deepseek, `memory.session_auto_commit.enabled: true` |
| `~/.openviking/ovcli.conf` (0600) | `url` + `api_key` (user key) for `ov` CLI and Codex plugin |
| `~/.openviking/models/` | embedding model cache (~46 MiB) |
| `~/openviking/data/` (workspace) | OpenViking memories/resources |
| `~/.config/systemd/user/openviking-server.service` | New user unit (`ExecStart=…/openviking-server`, env `OPENVIKING_PUBLIC_BASE_URL`, `Restart=on-failure`) |
| `~/.cloudflared/config.yml` + Cloudflare DNS | New ingress `viking.shareasoneapp.com → 127.0.0.1:1933`; restart `cloudflared-hermes.service` |
| `~/.hermes/plugins/**`, `~/.hermes/config.yaml`, `~/.hermes/.env` | openviking plugin 3.0.2, `memory.provider: openviking`, `memory.openviking.*`, `mcp_servers.openviking` (loopback, trust full), Node bridge |
| `~/.codex/config.toml`, `~/.codex/plugins/**` | Codex CLI login + OpenViking plugin + hooks trust |
| `~/.kiro/settings/mcp.json`, `~/.kiro/steering/openviking.md` | Kiro CLI MCP server entry + steering rules |
| `~/.hermes/skills/autonomous-ai-agents/{codex-delegate,kiro-delegate}/SKILL.md` | New delegation skills |
| backups | `~/.hermes/backups/2026-12-16/` (config.yaml, .env, cloudflared/config.yml) + openviking data/config backup |

## 5. Phases (report after each; wait for 「继续」; restarts separately confirmed)

### Phase 0 — Backup + go
1. `mkdir -p ~/.hermes/backups/2026-12-16 && cp -p ~/.hermes/config.yaml ~/.hermes/.env ~/.cloudflared/config.yml ~/.hermes/backups/2026-12-16/ && chmod 600 …/.env`
2. Confirm: D5 Docker now/later/skip; Codex+Kiro installed on VPS (needed for Hermes delegation) vs PC only; hostname `viking.shareasoneapp.com` OK.
3. Report.

### Phase 1 — OpenViking server (standalone, api_key mode)
1. `uv venv ~/openviking/venv --python 3.13`; `uv pip install --python ~/openviking/venv/bin/python "openviking[local-embed]>=0.5.0,<0.6"` + pinned `llama-cpp-python==0.3.30` aarch64 wheel (URL + sha256 as in the Hermes plugin's `local_packages.py`); confirm `openviking-server --version`; validate local embedder loads `bge-small-zh-v1.5-f16` and returns a 512-dim non-zero vector.
2. Write `~/.openviking/ov.conf` (0600): server 127.0.0.1:1933 `auth_mode: api_key` + random `root_api_key`; `storage.workspace`; `embedding.dense = {provider: "local", model: "bge-small-zh-v1.5-f16", dimension: 512, cache_dir: ~/.openviking/models}`; `vlm = {provider: "openai", model: "deepseek-v4-flash", api_base: "https://api.deepseek.com", api_key: <DEEPSEEK_API_KEY>, temperature: 0.0, max_retries: 2}`. (Alternative: `openviking-server init` wizard, then add auth_mode.)
3. `openviking-server doctor` → ok; start; `curl 127.0.0.1:1933/health` → ok/ready, embedding ok.
4. Admin API with root key: create account `personal` + admin user `hermes` → save returned user key into `~/.openviking/ovcli.conf` (0600, with url). Verify: no key → 401 on `/api/v1/fs/ls?uri=viking://`; user key → 200; `ov ls viking://` works.
5. systemd user unit `openviking-server.service` (enabled, `Restart=on-failure`, env `OPENVIKING_PUBLIC_BASE_URL`), `systemctl --user daemon-reload && systemctl --user enable --now openviking-server`; verify active + listening only on 127.0.0.1:1933.
6. Disk check: `du -sh ~/openviking ~/.openviking /`, expect < 1.5 GB added.
7. Rollback: `systemctl --user disable --now openviking-server`; remove `~/.openviking`, `~/openviking`. Report.

### Phase 2 — Hermes provider wiring
1. `hermes plugins install openviking` (accept npm bridge install) → `hermes plugins list | grep -i openviking` shows 3.0.2.
2. `hermes memory setup` (PTY) → openviking → **own server** (or "existing OpenViking CLI profile" from `~/.openviking/ovcli.conf`) → URL `http://127.0.0.1:1933` + user key. Expected writes: `memory.provider: openviking`, `memory.openviking.*`, `mcp_servers.openviking` (loopback → trust full), bridge installed.
3. Verify: `hermes memory status` → Provider openviking, available; `diff -u` backup/config.yaml (mask secrets); `.env` key names only. Do NOT run `hermes openviking local …` (no Quick Local in this design).
4. Report; wait for 「继续」 before restart.
5. **Phase 2b (confirmed):** restart Hermes: `systemctl --user restart hermes-gateway.service`; resolve pending restart of `hermes serve` pid 1448011 (relaunch desktop SSH serve / desktop reconnects). Verify status + new pids; confirm `hermes mcp list` or `/reload-mcp` shows openviking tools.
6. Acceptance (fresh session): `hermes chat -q` → `mcp__openviking__remember` test fact → `mcp__openviking__search` it; built-in MEMORY/USER still injected. Report.

### Phase 3 — Cloudflare Tunnel exposure
1. Edit `~/.cloudflared/config.yml`: add before catch-all:
   ```yaml
   - hostname: viking.shareasoneapp.com
     service: http://127.0.0.1:1933
   ```
2. `cloudflared tunnel route dns 7427a197-9c90-43aa-8db5-da5a7a87b732 viking.shareasoneapp.com` (cert.pem present). Verify DNS → CF.
3. **Confirm before restart:** `systemctl --user restart cloudflared-hermes.service`; check logs for both hostnames; `https://hermes.shareasoneapp.com` still works.
4. Verify from outside: `curl https://viking.shareasoneapp.com/health` → ok; `curl -o /dev/null -w '%{http_code}' 'https://viking.shareasoneapp.com/api/v1/fs/ls?uri=viking://'` → **401**; with `X-API-Key: <user key>` → 200; Streamable HTTP `/mcp` sanity check.
5. Decide `/studio`: leave open (key required?) or Cloudflare WAF/Access; rate-limit option. Report.

### Phase 4 — Codex CLI + shared memory
1. Install Codex CLI for `hermes` user (npm global `@openai/codex` or official installer); headless login (device code; never paste tokens into chat); `codex --version` ≥ 0.145 preferred.
2. OpenViking Codex plugin: `codex plugin marketplace add volcengine/OpenViking`, `codex plugin add openviking-memory@openviking`; ensure `~/.codex/config.toml` `[features] plugin_hooks = true`; first launch trust hooks (read-only review); confirm `openviking-memory` enabled in `/plugins`. Connection: `~/.openviking/ovcli.conf` (loopback URL + user key) shared with Hermes.
3. Enable `memory.session_auto_commit.enabled: true` in ov.conf; restart openviking-server (own service).
4. Verify: `OPENVIKING_DEBUG=1` logs at `~/.openviking/logs/codex-hooks.log`; ask Codex to search the fact Hermes wrote; write a new fact in Codex session, exit gracefully (`/quit` or end of `codex exec`), confirm commit, then read from Hermes (`hermes chat -q` search). Report.

### Phase 5 — Kiro CLI + shared memory (MCP only)
1. Install `kiro-cli` (official installer); headless login (`kiro-cli login` device code / `KIRO_API_KEY` for CI); confirm version.
2. MCP config `~/.kiro/settings/mcp.json`: server `openviking` with URL `https://viking.shareasoneapp.com/mcp` (or loopback `http://127.0.0.1:1933/mcp`) + `X-API-Key` header (env placeholder if Kiro supports env expansion); if remote MCP unsupported → stdio proxy from OpenViking Agent Plugins. Auto-approve read/search tools only.
3. Steering file `~/.kiro/steering/openviking.md`: recall before answering (search → read), retain durable facts (`remember`), no secrets.
4. Verify: `kiro-cli chat --no-interactive --require-mcp-startup "search OpenViking for <fact>"` → returns Hermes-written fact; write from Kiro → read from Hermes. Report.

### Phase 6 — Hermes delegation to Codex/Kiro
1. Skills `codex-delegate`, `kiro-delegate` under `~/.hermes/skills/autonomous-ai-agents/`: headless invocation, summary/JSON output, read-only sandbox default, cwd = project, timeout, no interactive prompts; update `rules/skills/INDEX.md`.
2. Read-only link test: ask Hermes to have Codex answer "what does scripts.lint run in <project>" (answer must come from Codex); then write test (create + delete temp file).
3. Approval gates in SOUL/skill: build & local lint auto-approvable; browser tests / push / PR / merge each require explicit approval; human merges. Kanban optional via `hermes kanban`.
4. Docker isolation per Phase 0: if `sudo usermod -aG docker hermes` done → container with `/workspace` (project) + `/root` (tool state volume), non-privileged + Codex seccomp profile; else run on host with Codex's own sandbox and note the gap. Report.

### Phase 7 — Evaluation: OpenViking (RAG) vs Hindsight (graph memory)
1. Build corpus + query set (D6) as JSON + runner script talking to OpenViking HTTP API (`ov`/REST) and later Hindsight API; tabular output.
2. Run OpenViking baseline; save results + injected-context snapshots.
3. Later (separate plan/phase): Hindsight via Docker (needs docker group), fixed bank, API bound to loopback + cloudflared hostname (no Tailscale), console 9999 loopback only, separate agent/console keys 0600; Hermes native Hindsight provider + Codex via its installer; Kiro via MCP. Back up before updates; never `docker compose down -v`.
4. Compare: hit rate, multi-hop, staleness, latency, token cost, write effort; conclusion to `contexts/survey_sessions/openviking_vs_hindsight/report.md`.

### Phase 8 — Ops & docs
1. Health: openviking-server unit `Restart=on-failure`; optional 15 min cron `/ready` check (failures only); cloudflared logs.
2. Backup: add `~/.openviking` (ov.conf/ovcli.conf) + `~/openviking/data` to `~/.hermes-backup/backup.sh`; decide gpg vs plaintext (contains personal memories + DeepSeek key).
3. Update `contexts/daily_records/2026-12-16.md`, `hermes-disaster-recovery` skill, `WORKSPACE.md`; write skill `openviking-shared-memory` (commands, auth model, tunnel).

## 6. Rollback (summary)
- OpenViking only: `systemctl --user disable --now openviking-server`; remove cloudflared ingress + restart; `hermes memory off`; `hermes plugins remove openviking`; `hermes mcp remove openviking`; restore `config.yaml`/`.env` from backup; restart gateway (confirmed).
- Codex: `codex plugin remove openviking-memory`; logout if desired. Kiro: remove mcp.json entry + steering file. Delegation skills: delete files.
- Data: `~/openviking/data` retained unless deleted explicitly.

## 7. Risks / open questions
1. **Kiro MCP remote support unverified** (docs show stdio command servers) — check after install; fallback stdio proxy.
2. **Codex plugin prerequisites** (Codex version, `plugin_hooks`, hook trust) — verify right after install; fallback MCP-only Codex.
3. **Embedding model small** `bge-small-zh-v1.5-f16` (512d): Chinese good, English/technical jargon weaker; switching model later requires reindex.
4. **VLM = DeepSeek text-only**: no image understanding for extraction; fine for text.
5. **Public endpoint**: holder of user key can read/write memories; consider CF Access/WAF, block `/studio`, key rotation procedure. `/health` unauthenticated by design.
6. **Quick Local rejected**: `trusted` auth + profile-private key unsuitable for tunnel/multi-agent; don't mix `hermes openviking local …`.
7. **Docker isolation needs sudo** (add `hermes` to docker group) — otherwise no container sandbox.
8. **Restarts**: hermes-gateway / hermes serve / cloudflared / openviking-server — each confirmed separately; cloudflared restart briefly drops hermes.shareasoneapp.com.
9. **Disk**: ~0.5–1.5 GB added; `/` at 71% — keep under disk-guard 85%.
10. **Hindsight later** requires Docker group access; only one external memory provider active at a time on Hermes → compare sequentially with the same corpus/scripts.

## 8. Open questions for you
1. Confirm standalone server + `viking.shareasoneapp.com` hostname (or another subdomain)?
2. Install Codex CLI + Kiro CLI on the VPS under `hermes` (needed for Hermes to delegate), or keep them on PC only?
3. Docker isolation for delegated agents: add `hermes` to docker group (needs your sudo) now, or skip initially and rely on Codex's built-in sandbox?
4. Save OpenViking data + config (personal memories + DeepSeek key copy + root key) in the weekly private backup: yes (gpg?) / no?
