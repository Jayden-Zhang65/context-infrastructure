# OpenViking as Hermes Memory Provider — Implementation Plan

**Goal:** Make the default Hermes profile (`~/.hermes`) use OpenViking as its external memory provider, running entirely on this SG box, with built-in MEMORY.md/USER.md untouched.

**Architecture:** Hermes plugin `openviking` 3.0.2 (catalog, community, pinned `69cfdc1d`) + a Node bridge (`@openviking/hermes-plugin` 3.0.2 from npm, needs Node ≥ 22.19) + a private OpenViking HTTP server. The plugin handles automatic capture/recall per turn through the Node bridge and registers the server's MCP tools (`mcp__openviking__*`). The built-in memory stays active and is mirrored into OpenViking.

**Tech stack:** Hermes v1.0.4 → plugin 3.0.2 → Node v24.18.0 (nvm) → OpenViking server 0.5.x (PyPI) + llama-cpp-python 0.3.30 (aarch64 wheel) + local embedding model `bge-small-zh-v1.5-f16` (512 dim).

---

## 1. Verified current state (read-only checks, 2026-12-16 13:09 +08)

| Check | Result |
|---|---|
| Hermes | v1.0.4 (2026.9.24), git install at `~/.hermes/hermes-agent`, Python 3.14.9 |
| `hermes memory status` | `Provider: (none — built-in only)` |
| `memory` config | `memory_enabled/user_profile_enabled: true`, limits 2200 / 1375 chars (MEMORY is currently 100%) |
| `hermes plugins list` | `openviking` **not installed**; catalog offers 3.0.2 @ `69cfdc1d` (community, category memory) → `hermes plugins install openviking` |
| `hermes openviking` command | Not available yet (appears only after plugin install) |
| Node | v24.18.0 / npm 12.0.2 at `~/.nvm/versions/node/v24.18.0/bin` (requirement ≥ 22.19 met) |
| Python / OS | 3.14.9, aarch64 (Oracle SG, Oracle Linux 9). PyPI has `openviking-0.5.9-cp310-abi3-manylinux_2_31_aarch64`; pinned llama-cpp-python 0.3.30 has a `py3-none-manylinux2014_aarch64` wheel |
| Disk / RAM | `/` 71% used, 13 GB free; RAM 10 Gi (7.5 available). Disk-guard thresholds 85/88/92/95 |
| Ports | 1933, 8000, 8080 free. Quick Local prefers 1934–1953 |
| Existing `~/.openviking` | Does not exist; no `openviking-server` / `ov` / `ollama` binaries |
| Keys in `~/.hermes/.env` (names only) | `DEEPSEEK_API_KEY`, `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `AEROLINK_API_KEY`, … — `model.default` = `deepseek-v4-flash` via `https://api.deepseek.com` (static key, usable for Quick Local's extraction LLM) |
| Pending store | `hermes serve` pid 1448011 has a pending manual-restart reminder from an earlier update — a restart is needed anyway to load the provider |
| Workspace | `~/.hermes/context-infrastructure` clean; this plan is the only file added |

What the catalog entry says about 3.0.2 (verified from `hermes plugins info openviking` and the pinned README/CONFIGURATION.md):

- Automatic capture and recall run a Node bridge on every turn; tools come from the server via HTTP MCP (names changed from `viking_*` to `mcp__openviking__*`: `search`, `read`, `remember`, `forget`, `write`, `set_acl`, `privacy_upsert`).
- Setup adds `mcp_servers.openviking` to `config.yaml`. Loopback server (incl. Quick Local) gets `trust: full` (tools run without approval, also in cron and delegated agents); remote servers get `trust: untrusted`.
- Quick Local installs a private runtime under `$HERMES_HOME/openviking/` (`runtime/`, `data/`, `models/`, `ov.conf`, `ovcli.conf`), starts the server on 1934–1953, stores its root key as `OPENVIKING_QUICK_LOCAL_API_KEY` in `~/.hermes/.env`, and copies the active Hermes LLM connection (DeepSeek) into a 0600 file for extraction. Server log: `~/.hermes/logs/openviking-server.log`. The server **keeps running after Hermes exits and after plugin removal** (stop with `hermes openviking local stop`).

## 2. Deployment choice (decide before Stage 1)

| Option | What it is | Pros | Cons |
|---|---|---|---|
| **A. Quick Local** (recommended) | Wizard installs OpenViking 0.5.x + local embedding + Node bridge into `~/.hermes/openviking/` | One command, data stays on this box, active DeepSeek key reused for extraction, local embedding is Chinese-optimised (`bge-small-zh-v1.5`), managed via `hermes openviking local …` | ~0.5–1 GB new files; downloads PyPI/npm at setup; server survives Hermes exit (must manage); no image understanding if extraction model is text-only DeepSeek |
| B. Own self-hosted server | `uv tool install openviking` + `openviking-server init/doctor` + own supervision | Full control of embedding/VLM/port; reviewed release pin | Need to supply an OpenAI-compatible embedding provider yourself (DeepSeek has none; OpenRouter has none) and manage a service without sudo (user systemd needs linger) |
| C. Volcengine managed cloud | Point at `https://api.vikingdb.cn-beijing.volces.com/openviking` with a Volcengine API key | No local install | All turns / tool output / MEMORY.md / USER.md edits go to Volcengine cloud (privacy); cross-border latency; first 50 files free then paid |

**Recommendation: A (Quick Local).** It is the path the plugin's wizard is built for, keeps private memories on the Oracle SG box, and uses the existing static DeepSeek key. B/C remain fallbacks if Quick Local install fails.

## 3. Files and paths that will change

| Path | Change |
|---|---|
| `~/.hermes/plugins/**` (plugin install dir) | openviking plugin 3.0.2 + `node_modules/@openviking/hermes-plugin` |
| `~/.hermes/config.yaml` (via `hermes memory setup`, never hand-edited) | `memory.provider: openviking`, `memory.openviking.*` (`recall_limit`, `recall_scope`, budget…), `mcp_servers.openviking` (url `http://127.0.0.1:1934/mcp`, headers using `${OPENVIKING_QUICK_LOCAL_API_KEY}` placeholders, `trust: full`) |
| `~/.hermes/.env` (0600) | `OPENVIKING_QUICK_LOCAL_API_KEY=…` (generated by setup) |
| `~/.hermes/openviking/` | New: `runtime/` (venv + openviking + llama-cpp-python), `data/` (workspace/memories), `models/` (~46 MiB embedding model), private `ov.conf`/`ovcli.conf`/extraction key (0600) |
| `~/.hermes/logs/openviking-server.log` | New server log |
| `~/.hermes/openviking/` (plugin flow state) | `hooks/`, `pending/`, `state/` (per CONFIGURATION.md, inside the same tree) |
| `~/.hermes-backup/backup.sh` | Optional: include `~/.hermes/openviking/data` + `ov.conf` in the weekly private backup (decide separately) |
| `~/.hermes/context-infrastructure/rules/skills/hermes-disaster-recovery/…` | Optional doc note after install |

Backups taken in Stage 0: `~/.hermes/backups/2026-12-16/` copies of `config.yaml` and `.env` (0600).

## 4. Step-by-step plan (staged — report at each stage, wait for 「继续」)

### Stage 0 — Backup and final go

1. `mkdir -p ~/.hermes/backups/2026-12-16 && cp -p ~/.hermes/config.yaml ~/.hermes/.env ~/.hermes/backups/2026-12-16/ && chmod 600 ~/.hermes/backups/2026-12-16/.env`
2. Confirm answer to the one question: **A / B / C** (and whether data may be sent to DeepSeek for extraction; it already is, as the chat model).
3. Expected: backup files exist; `hermes memory status` still shows built-in only.

### Stage 1 — Install plugin + Node bridge

1. `hermes plugins install openviking` (accept the offered npm install of `@openviking/hermes-plugin` 3.0.2).
2. Verify: `hermes plugins list | grep -i openviking` → `openviking 3.0.2 enabled community`.
3. Verify command exists: `hermes openviking local status` → reports not initialized (no server yet).
4. Check config diff vs backup: only plugin registry should have changed; `memory.provider` still unset; nothing is active yet (install is inert).
5. Report; wait for 「继续」.

### Stage 2 — Run the setup wizard (Quick Local)

1. `hermes memory setup` is interactive. Drive it in a PTY (`terminal(background=true, pty=true)` + `process_manage` write, or tmux) and answer:
   - provider picker → **openviking**
   - deployment → **Quick Local** (wizard wording varies; it offers Quick Local / OpenViking Service (Volcengine cloud) / own server / existing `ovcli.conf` profile)
   - confirm extraction uses the active Hermes LLM connection (= `deepseek-v4-flash`, `https://api.deepseek.com`, static key)
   - confirm installation (it installs the npm bridge if missing, then the private runtime: `uv venv ~/.hermes/openviking/runtime`, `openviking[local-embed]>=0.5.0,<0.6` + pinned llama-cpp-python 0.3.30 wheel, downloads the ~46 MiB `bge-small-zh-v1.5-f16` model, validates embedding, selects a free port in 1934–1953, starts the server, writes `mcp_servers.openviking`)
2. Do **not** set `memory.provider` manually beforehand; the wizard writes it after validation.
3. Watch for failures: pip/uv resolution errors, wheel hash mismatch, model download timeout (600 s limit), port collision, "Hermes' LLM provider did not resolve reusable static credentials" (would mean the active model is not a static-key provider — then fall back to Stage 2-alt: set the active model to the DeepSeek provider explicitly or use option B).
4. After success read back: `hermes memory status`, `diff -u <backup>/config.yaml ~/.hermes/config.yaml` (mask secret lines), and list the new `.env` key **names only**.
5. Report what the wizard wrote and the chosen port; wait for 「继续」.

### Stage 3 — Verify server and provider (no restart yet)

1. `hermes openviking local status` → runtime/server running, port (expected 1934).
2. `curl -s http://127.0.0.1:1934/health` → `{"status":"ok","healthy":true,…}`.
3. `curl -s http://127.0.0.1:1934/ready` → `status: ready`, checks `agfs: ok`, `vectordb: ok`, `api_key_manager: ok`, `embedding: ok`.
4. `tail -n 40 ~/.hermes/logs/openviking-server.log` → no tracebacks.
5. `hermes memory status` → `Provider: openviking` and status `available` (note: `available` only proves config, not connectivity — steps 2–3 prove the server).
6. `du -sh ~/.hermes/openviking/*` and `df -h /` → total added should be well under 1.5 GB and `/` still < 85% (disk-guard threshold).
7. Note tool names will only appear after Hermes restarts (Stage 4). Report; wait.

### Stage 4 — Restart Hermes service (separate explicit confirmation)

1. Current gateway/serve pid 1448011 already has a pending manual-restart reminder. Restart via `hermes gateway restart` (or relaunch `hermes serve` / `hermes dashboard` as currently run — verify with `hermes gateway status` first), then `hermes gateway status` → running, new pid.
2. Built-in memory and the provider are loaded per process; **this chat session will not see new tools** until a new session starts.
3. MCP check: `hermes mcp list` / `hermes mcp test openviking` (if supported) or `/reload-mcp` in a session → server connected, tools listed.
4. Report; wait.

### Stage 5 — End-to-end acceptance (fresh Hermes session, one-shot is enough)

1. `hermes chat -q "List which openviking memory tools you have and what the memory system prompt says."` → expect `mcp__openviking__*` tools (search/read/remember/forget/write/…) and an OpenViking injected-context block alongside the built-in MEMORY/USER block.
2. In a fresh session ask the agent to call `mcp__openviking__remember` with a test fact `"OpenViking 验收测试 2026-12-16 <随机串>"`, then `mcp__openviking__search` for it → returns a `viking://` URI; `mcp__openviking__read` returns L0/L1/full.
3. Automatic flow: hold a normal conversation turn mentioning a fact, end session, check `~/.hermes/logs/openviking-server.log` and `find ~/.hermes/openviking/data -newer <marker>` for session/memory writes; confirm next session's prefetch injects context (server commits are token-threshold 20,000 by default, so manual `remember` is the deterministic path; session commit may take an idle interval).
4. Native mirror: in a session, call the built-in `memory` tool to add then remove an entry → confirm the mirror registry `$HERMES_HOME/openviking/memory_mirror_registry.json` records both operations and the server's `viking://user/<user>/memories/` tree reflects the add/remove.
5. Confirm built-in MEMORY.md / USER.md still injected and editable (`hermes memory status` shows built-in ✓ + provider openviking).
6. Report pass/fail per item; fix or roll back on failures.

### Stage 6 — Operations and documentation

1. Server lifecycle: plugin starts/restarts the server on demand; document `hermes openviking local status|start|stop|restart`. Optional: add a 15 min check to the existing `~/netmon` style cron that curls `/ready` and logs only failures — no auto-restart unless you want it.
2. Disk: confirm `du -sh ~/.hermes/openviking` stays within disk-guard budget; note growth source is `data/`.
3. Backup: decide whether `~/.hermes/openviking/data` and `ov.conf` join the weekly private backup (they contain personal memories + the DeepSeek key copy + server root key). If yes, update `~/.hermes-backup/backup.sh` and the `hermes-disaster-recovery` skill; if no, note the gap.
4. Tuning knobs later (only if recall feels noisy/large): `hermes config set memory.openviking.recall_limit 4`, `memory.openviking.profile_token_budget 4000`, `memory.openviking.recall_scope peer`.
5. Record the result in `contexts/daily_records/2026-12-16.md`; add pitfalls to the skill if any new ones appear (e.g. wheel/Node issues).

## 5. Rollback

1. `hermes memory off` → built-in only (OpenViking data stays on disk, no deletion).
2. `hermes openviking local stop` → kills the managed server; `rm -rf ~/.hermes/openviking` only if you want the data gone.
3. `hermes mcp remove openviking`; `hermes plugins remove openviking`.
4. Restore `~/.hermes/config.yaml` and `~/.hermes/.env` from `~/.hermes/backups/2026-12-16/` (copy back, keep 0600), then `hermes gateway restart` (confirmed).
5. Verify: `hermes memory status` → `Provider: (none — built-in only)`; built-in memory intact.

## 6. Risks, tradeoffs, open questions

- **Community plugin + runtime version drift:** plugin is tier `community`; the wizard installs the newest OpenViking 0.5.x from PyPI (hash-checked against PyPI's own digest, not a reviewed version) and the npm bridge at the plugin's pinned version. Mitigation: install only via the curated catalog pin, keep config backups, know the rollback path.
- **localhost MCP = `trust: full`:** OpenViking tools including `forget`, `write`, `set_acl` run without approval, also in cron and delegated agents. Server stays bound to `127.0.0.1` on a non-default port with `trusted` auth + root key in `.env`; do not expose 1934 publicly.
- **Server outlives Hermes and plugin removal:** after uninstalling, the Quick Local server still runs until `hermes openviking local stop`.
- **Extraction model is DeepSeek-v4-flash (text-only):** summaries/extraction work on text; images in conversation history have no vision model unless a multimodal VLM is configured later (would require own-server mode or re-init with a VLM). Acceptable unless image memory matters.
- **DeepSeek key copy:** the wizard copies the key into a 0600 file under `~/.hermes/openviking/`; if the key is rotated, extraction breaks until setup is re-run (or the private file is updated).
- **Disk:** ~0.5–1 GB added; `/` was 71% used (13 GB free) — fine, but monitor with disk-guard.
- **Prompt size / cost:** each turn injects provider profile context (budget 6000 tokens default) and extracted summaries; DeepSeek calls for extraction are billable (small).
- **Restart needed:** the gateway is relaunched; existing chat sessions don't get the new tools until a new session.
- **Open questions for you:** (1) A Quick Local vs B own server vs C Volcengine cloud; (2) OK for extraction to call DeepSeek with your existing key; (3) should `~/.hermes/openviking/data` join the weekly private backup?
