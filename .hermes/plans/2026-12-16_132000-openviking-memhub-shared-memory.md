# OpenViking Shared Memory ("memhub") + Hermes→Codex/Kiro Delegation — Implementation Plan (rev 2)

Rev 2 incorporates your answers: hostname `memhub`, Cloudflare Workers AI embeddings, `/data` 50 GB volume, PC-primary workspace question, Docker isolation analysis, Oracle Object Storage backup. Supersedes `2026-12-16_131500-openviking-memory-provider.md`. Nothing executed yet.

## 0. Goal & success criteria

1. Hermes (default profile, VPS) delegates coding tasks to Codex CLI and Kiro CLI, with rules/approval in Hermes; works whether the CLIs run on the VPS (Hermes-driven) or on the PC (memory shared through memhub).
2. Hermes, Codex and Kiro read/write **one shared memory**: OpenViking server on this VPS, reached at `https://memhub.shareasoneapp.com/mcp` from outside and `http://127.0.0.1:1933` locally.
3. No Tailscale; public access via the existing Cloudflare Tunnel; API-key auth enforced (unauth → 401).
4. Memory data on the dedicated 50 GB `/data` volume, backed up to Oracle Object Storage.
5. Later: replay the same corpus against Hindsight (graph memory) to compare RAG vs graph retrieval.

## 1. Verified environment (read-only checks, 2026-12-16/17)

| Item | State |
|---|---|
| Hermes | v1.0.4, `~/.hermes/hermes-agent`, Python 3.14.9; `memory.provider` unset (built-in only); user unit `hermes-gateway.service` active (pid 2355459, 127.0.0.1:9120); `hermes serve --isolated` pid 1448011 pending restart |
| Plugin catalog | `openviking` 3.0.2 (community, `69cfdc1d`) not installed; Node bridge `@openviking/hermes-plugin` 3.0.2 (Node ≥ 22.19; Node v24.18.0 present) |
| OpenViking | not installed; `~/.openviking` absent; ports 1933/1934+ free |
| Agents | `codex`, `kiro`, `kiro-cli`, `claude`, `opencode` not installed on VPS |
| Tunnel | `cloudflared-hermes.service` active; tunnel `7427a197-9c90-43aa-8db5-da5a7a87b732`; `~/.cloudflared/config.yml` currently only `hermes.shareasoneapp.com → 127.0.0.1:9120`; `cert.pem` present |
| Disk | `/` 43G, 71% used, 13G free; **`/data` = 50G XFS on `/dev/sdb`, mounted, 389M used, 50G free, owner root:root 755** (fstab `nofail`); `/data` needs one chown before hermes can write |
| Backup tooling | `rclone` at `~/.local/bin/rclone` but **no config**; no `oci` CLI; `tar` + `gpg` present; `restic` absent; OpenViking CLI has `ov backup` / `ov restore` (`.ovpack`), `ov export` / `ov import`, `snapshot commit/restore/log` |
| Runtime | aarch64 Oracle Linux 9, 10 Gi RAM (7.5 avail), `uv` at `~/.hermes/bin/uv`, Node v24.18.0; no sudo; groups `hermes,wheel`; **not** in `docker` group (socket root:docker; docker only usable by `zsmile`) |
| LLM keys (names only) | `DEEPSEEK_API_KEY`, `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `AEROLINK_API_KEY`, …; default model `deepseek-v4-flash` @ `https://api.deepseek.com` |
| Embedding (chosen) | Cloudflare Workers AI OpenAI-compatible endpoint `https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai/v1` + `/embeddings`, Bearer CF API token (Workers AI permission). OpenViking supports this via `embedding.dense.provider: "openai"` with custom `api_base` (docs: OpenAI-compatible provider example; set `encoding_format: "float"`) |
| CF model dims | `bge-m3` 1024d, 60k ctx, $0.0118/M tokens; `qwen3-embedding-0.6b` 1024d, 8k ctx, $0.0118/M; `embeddinggemma-2` 768d multimodal, $0.0017/M (needs task prefixes); `bge-small-en-v1.5` 384d; `bge-base-en-v1.5` 768d; `bge-large-en-v1.5` 1024d; `plamo-embedding-1b` 2048d (JP-focused). Free tier: 10,000 neurons/day (~9M bge-m3 tokens/day) |
| OpenViking embedding constraints | `provider` ∈ openai/azure/volcengine/vikingdb/jina/ollama/gemini/voyage/dashscope/minimax/cohere/litellm/local; `dimension` must match the model; model identity/dimension are **create-only** (change later = reindex) |
| OCI Object Storage | Always Free: **20 GB combined** Standard/Infrequent/Archive + 50,000 requests/month; beyond that Standard ≈ $0.0255/GB-month (Infrequent ≈ $0.01, retrieval fee). Access via S3-compatible endpoint (Customer Secret Key) with rclone |

## 2. Architecture

```
                 PC (primary workspace, Codex/Kiro desktop or CLI)
                     │  git pull/push (shared work repo)     │ HTTPS + API key
                     ▼                                       ▼
        ┌────────────────────────────┐         https://memhub.shareasoneapp.com
        │  PC files stay on PC       │         (existing Cloudflare Tunnel, new ingress)
        └────────────────────────────┘                   │
                                             ┌───────────┴────────────┐
                                             │  OpenViking "memhub"   │ 127.0.0.1:1933
                                             │  auth_mode: api_key    │ data: /data/openviking/data
                                             │  embed: Cloudflare     │ config: ~/.openviking/ov.conf
                                             │   @cf/baai/bge-m3 1024 │ systemd --user unit
                                             │  vlm: deepseek-v4-flash│
                                             └───┬────────┬───────┬───┘
                                      loopback   │        │       │  loopback
                                   Hermes 3.0.2  │  Codex CLI + OV  │  Kiro CLI (MCP)
                                   (Node bridge + MCP tools)  plugin (hooks+MCP)  + steering
                                                 │
                                   Hermes delegates via terminal:
                                     codex exec … / kiro-cli chat --no-interactive …
                                     (in /data/projects/<repo> clone or Docker sandbox)
```

Sharing model: one OpenViking account + one user (single shared user key) → one `viking://user/<user>/memories/` tree; `recall_scope: shared`; per-agent peer ids only for attribution. Server binds 127.0.0.1:1933; external clients go through the tunnel; no inbound firewall change.

## 3. Design decisions

### D1. Standalone server, `api_key` auth, CF embeddings, `/data` storage
- Quick Local is rejected: it uses `trusted` auth + Hermes-profile-private key + `$HERMES_HOME` paths; OpenViking docs require `api_key` mode before exposing behind a proxy and say `trusted` must not be given to callers who can set identity headers.
- Install: `uv venv /data/openviking/venv --python 3.13` + `uv pip install "openviking>=0.5.0,<0.6"` — **no `[local-embed]`, no llama-cpp-python wheel, no local model download** (embedding goes to Cloudflare). VLM = DeepSeek API. Server has no local model files.
- `ov.conf` (0600):
  - `server`: `host 127.0.0.1`, `port 1933`, `auth_mode: "api_key"`, random `root_api_key`
  - `storage.workspace`: `/data/openviking/data` (root-owned `/data` → Phase 0 chown)
  - `embedding.dense`: `{provider: "openai", api_base: "https://api.cloudflare.com/client/v4/accounts/<CF_ACCOUNT_ID>/ai/v1", api_key: <CF_API_TOKEN>, model: "@cf/baai/bge-m3", dimension: 1024, encoding_format: "float"}`
  - `vlm`: `{provider: "openai", model: "deepseek-v4-flash", api_base: "https://api.deepseek.com", api_key: <DEEPSEEK_API_KEY>, temperature: 0.0, max_retries: 2}`
  - `memory.session_auto_commit.enabled: true`
- Model choice (decided 2026-12-16): **`@cf/qwen/qwen3-embedding-0.6b`** — 1024d, 8k ctx, $0.0118/M tokens, stronger on code/technical text, open weights so self-hosting the same model is the no-rebuild fallback; alternative `@cf/baai/bge-m3` (1024d, 60k ctx). `embeddinggemma-2` (768d) is cheapest but needs task-prefix instructions and is riskier for OpenViking's plain OpenAI client; not recommended.
- Privacy tradeoff (explicit): memory text (including snippets of conversations) is sent to Cloudflare Workers AI for embedding, and to DeepSeek for extraction. Acceptable per your request; if you later want offline embeddings, switch provider to `local` (bge-small-zh) — requires reindex since model/dimension change is create-only.
- Validation risk: CF's OpenAI-compat `/ai/v1/embeddings` must accept `model: "@cf/baai/bge-m3"` and float encoding. Phase 1 tests this with curl + a real embedding dimension check; fallbacks: set `encoding_format: "float"` (docs), model name form (verify), a tiny Cloudflare Worker proxy to `/ai/run/...`, or switch provider (Jina/OpenAI-compatible).

### D1a. Embedding 回退分析：Cloudflare → Google AI Studio (2026-12-16)

- **结论**：Google AI Studio（Gemini API）没有任何与 Cloudflare 模型"向量空间一致"的模型；切到 Google 必须重建索引（重新嵌入），但记忆内容（`viking://` 文件）不丢，重建是脚本化的 re-embed。OpenViking 文档原话：*"Changing embedding models can change vector semantics even when dimensions match. Plan index rebuilding before switching an existing dataset."* 所以"维度相同"不等于"不用重建"。
- **Google 可选模型**：`gemini-embedding-2`（多模态，8,192 tokens，128–3072 维可调，推荐 768/1536/3072；$0.20/M text，free tier 有但免费层内容可能被 Google 用于改进产品，付费层不用于训练）；`gemini-embedding-001`（纯文本，2,048 tokens，$0.15/M，Google 计划 2028-05-14 下线）。OpenViking 原生支持：`provider: "gemini"` + `query_param: "RETRIEVAL_QUERY"` / `document_param: "RETRIEVAL_DOCUMENT"`（api_key 用 Google AI Studio key）。
- **两平台没有同款模型**：Google AI Studio 不提供 `embeddinggemma-2`（开源权重，只能本地/第三方托管）；Cloudflare 不提供 `gemini-embedding-*`。
- **真正"免重建"的后备不是 Google，而是自托管同权重模型**：CF 上选 `@cf/baai/bge-m3`（开源权重 BAAI/bge-m3，1024 维，568M 参数）；若 CF 不再免费，在本机或任意 OpenAI-compatible 服务跑同一份 bge-m3（llama.cpp/Ollama 暴露 `/v1/embeddings`，OpenViking 用 `provider: "ollama"` 或 `"openai"` + 本地 api_base），同权重=同向量空间，不需要重嵌入（量化会带来极小数值差异，切后抽检即可）。
- **若接受切 Google**：改 `ov.conf` 的 embedding 为 `provider: "gemini"` + `model: "gemini-embedding-2"` + `dimension` → 维度/模型变了旧 collection 不兼容，用 `ov export`/`ov backup` 导出 ovpack，在新配置下 `ov import --vector-mode recompute`（重算全部向量），或重建 vector collection 后 `ov --sudo reindex viking:// --mode semantic_and_vectors --force` → 抽查 search。成本≈把全部记忆文本再嵌入一次（个人库通常 <1M tokens，< $0.2），时间分钟级。
- **决定**：仍用 CF bge-m3（1024 维）；免重建后备 = 自托管 bge-m3；Google AI Studio 作为"愿意付一次 reindex"的付费后备。若回退 Google 时想少折腾 collection，可用 Gemini 的 1024 维输出（128–3072 支持，但非 Google 推荐值，检索质量略降），仍须 `reindex --force`；想质量最好就用推荐维度并重建集合。

### D2. Tunnel hostname: `memhub.shareasoneapp.com`
Add ingress `memhub.shareasoneapp.com → http://127.0.0.1:1933` to `~/.cloudflared/config.yml`, `cloudflared tunnel route dns 7427a197-9c90-43aa-8db5-da5a7a87b732 memhub.shareasoneapp.com`, restart `cloudflared-hermes.service` (approved separately; hermes hostname blips seconds). Set `OPENVIKING_PUBLIC_BASE_URL=https://memhub.shareasoneapp.com`. Decide whether to block `/studio` at Cloudflare (WAF rule) — recommend blocking or requiring key.

### D3. Kiro = MCP + steering (no official integration)
`~/.kiro/settings/mcp.json` with OpenViking MCP server (`https://memhub.shareasoneapp.com/mcp` + `X-API-Key` header, or loopback `http://127.0.0.1:1933/mcp`); if Kiro's build doesn't support remote MCP, use the stdio proxy from OpenViking Agent Plugins. Steering `~/.kiro/steering/openviking.md`: search before answering about user/project history, `remember` durable facts, no secrets. No auto recall/capture on Kiro.

### D4. Codex = OpenViking Codex plugin (hooks + MCP)
Codex CLI installed on VPS with `plugin_hooks = true`; `codex plugin marketplace add volcengine/OpenViking` + `codex plugin add openviking-memory@openviking`; Codex ≥ 0.145 preferred for SessionEnd; trust hooks on first launch; `~/.openviking/ovcli.conf` (url + user key) shared with Hermes. Fallback: MCP-only config in `~/.codex/config.toml`.

### D5. PC primary workspace — shared space design (your Q2)
Two layers, keep them separate:
- **Memory layer = memhub** (single server-side store). Nothing about your PC files needs uploading for this. Any agent on PC or VPS that connects with the user key shares the same memories.
- **File layer = shared work repo, not a shared disk.** PC stays primary; create/use one private git repo per project as the exchange point. VPS gets a clone under `/data/projects/<repo>`. Hermes → Codex/Kiro work on a branch in the VPS clone; you `git pull` on PC to review. No whole-home upload, no duplicate copies to reconcile.
  - Non-git folders you want agents to *read*: add them as OpenViking **resources** (upload via MCP/`ov` add-resource) so they're searchable in memory — selective, not a mirror.
  - If you want continuous 2-way sync of a specific folder later: Syncthing as `hermes` user on VPS (Web UI loopback + optional `sync.shareasoneapp.com` tunnel hostname), PC runs Syncthing client; folder shares limited to project dirs; conflict risk if edited on both sides at once. Optional, not Phase 1.
- Two operating modes, both supported: (a) Codex/Kiro CLI installed on VPS under `hermes` → Hermes delegates via `codex exec` / `kiro-cli chat` inside the VPS repo clone; (b) Codex/Kiro on PC → those connect to memhub over the tunnel for shared memory; Hermes cannot click PC GUI apps, so delegation stays on the VPS side (or PC agents run independently, reading/writing the same memory).

### D6. Docker isolation — analysis (your Q3)
Current: docker socket `root:docker`; `hermes` is in `hermes,wheel` (wheel → sudo needs password), `zsmile` is in `docker`. Options:

| Option | What changes | Pros | Cons |
|---|---|---|---|
| **A. Add `hermes` to `docker` group** (recommended if container sandbox wanted) | One sudo command: `sudo usermod -aG docker hermes`; refresh groups for services (new login shell gets it; user systemd units need `sudo systemctl restart user@1002.service` or a VM reboot — simplest is reboot once; `hermes serve` from a new SSH/desktop session picks it up); verify `docker ps` as hermes; build sandbox image; run container with `/workspace` + named volume for `/root`; grant `/data/projects` ownership already hermes | Standard path, simple, skill just calls `docker exec`; zsmile's setup untouched | docker group is **root-equivalent on host** (container can mount `/`); image storage defaults to `/var/lib/docker` on `/` (13G free; a ~1–2 GB image is fine) |
| **B. Keep using zsmile's docker via sudoers** | User adds `/etc/sudoers.d/hermes-docker`: `hermes ALL=(zsmile) NOPASSWD: /usr/bin/docker`; Hermes invokes `sudo -u zsmile docker …`; container volumes/state owned via zsmile | hermes not in docker group; sudo log shows invocations | Same effective power (docker = root-equivalent) so no real security gain; extra indirection in every command; sudoers NOPASSWD is itself sensitive; volume permissions/ownership friction with /data owned by hermes |
| **C. No Docker — Codex built-in sandbox** | Nothing system-level; Codex `--sandbox read-only` / `workspace-write` (Landlock + seccomp on Linux) limits file writes and network per invocation | Zero privilege change; good enough for read-only verification and low-risk edits | Weaker isolation than a container (same filesystem view, host tooling visible); not the article's `/root` state volume pattern |

Recommendation: start Phase 6 with **C** for read-only link verification and small edits; add **A** (single sudo command + reboot or `sudo systemctl restart user@1002.service`) when you want the article's containerized "Coder" with persistent `/root` tool state. **B is not worth it** — it buys no isolation, only indirection. If you accept A's root-equivalence (normal on a single-user VPS), A is the cleanest. Also note: Docker container images live on `/` by default; if you prefer, move `data-root` to `/data/docker` in `/etc/docker/daemon.json` — needs sudo + docker restart and affects any existing zsmile containers, so only do it deliberately (I'd keep default while `/` stays < 85%).

### D7. Storage + Oracle Object Storage backup (your Q4)
- Layout: `/data/openviking/data` (OpenViking workspace), `/data/openviking/backups/` (local staging), `/data/projects/` (git clones for delegated work), venv at `/data/openviking/venv`. `/data` root-owned → Phase 0 user runs `sudo chown -R hermes:hermes /data` (or `sudo mkdir /data/openviking && sudo chown hermes:hermes /data/openviking`).
- Backup method (verified available): `ov backup` → restore-only `.ovpack` per scope, plus `ov export` and `snapshot` commands; workspace is a directory under `/data`. Combine: (1) periodic `ov backup`/tar snapshot of workspace + backup pack into `/data/openviking/backups/<date>/`; (2) `rclone sync` to OCI Object Storage (or `rclone` with `gpg` encryption: tar.gz → gpg → .gpg, since memory text is sensitive); (3) systemd `--user` timer (e.g. daily 03:30, weekly full); (4) restore drill once (download pack, `ov restore` into a scratch workspace and read a memory).
- OCI prerequisites (you do once in OCI console): bucket (e.g. `memhub-backup`), region, namespace, and either **Customer Secret Key** (S3-compatible access key/secret for rclone `s3` remote with provider Oracle + endpoint `https://<namespace>.compat.objectstorage.<region>.oraclecloud.com`) or OCI API key for the `oci` CLI. rclone has no config yet; config lives at `~/.config/rclone/rclone.conf` (0600).
- Cost/capacity note: Always Free Object Storage is **20 GB combined**; 50 GB local capacity is not 50 GB of backup. Memory text is small and compresses well — start with the free 20 GB, monitor bucket size; beyond it Standard ≈ $0.0255/GB-month. Use versioned/incremental (`rclone sync --backup-dir` or restic-style) so only deltas grow.

### D8. Evaluation RAG vs graph memory (Phase 7)
Same ~40-fact zh/en corpus (single-hop, temporal updates, multi-hop relations, preferences, duplicates/conflicts) + 20 queries; metrics hit@5, answer correctness, stale handling, latency p50/p95, injected tokens, manual `remember` count, cross-agent visibility. Run OpenViking first; Hindsight later (Docker, fixed bank, loopback + cloudflared hostname, console 9999 loopback; never `docker compose down -v`).

## 4. Paths that will change

| Path | Change |
|---|---|
| `/data/openviking/` | New: `venv/`, `data/` workspace, `backups/`; owned by `hermes` after Phase 0 chown |
| `/data/projects/<repo>` | Git clones for delegated Codex/Kiro work (Phase 6) |
| `~/.openviking/ov.conf` (0600) | server/api_key/root key, `/data/openviking/data` workspace, CF embedding, DeepSeek VLM, session_auto_commit |
| `~/.openviking/ovcli.conf` (0600) | url + user key (Hermes/Codex CLI/Kiro tooling) |
| `~/.config/systemd/user/openviking-server.service` | New user unit, `Restart=on-failure`, env `OPENVIKING_PUBLIC_BASE_URL=https://memhub.shareasoneapp.com` |
| `~/.config/systemd/user/memhub-backup.{service,timer}` | New backup unit/timer + script (ov backup + gpg + rclone to OCI) |
| `~/.config/rclone/rclone.conf` (0600) | OCI S3-compatible remote config |
| `~/.cloudflared/config.yml` + CF DNS | ingress `memhub.shareasoneapp.com → 127.0.0.1:1933` |
| `~/.hermes/plugins/**`, `~/.hermes/config.yaml`, `~/.hermes/.env` | openviking plugin 3.0.2, `memory.provider: openviking`, `mcp_servers.openviking` (loopback, trust full) |
| `~/.codex/config.toml`, `~/.codex/plugins/**` | Codex CLI + OpenViking plugin |
| `~/.kiro/settings/mcp.json`, `~/.kiro/steering/openviking.md` | Kiro MCP + steering |
| `~/.hermes/skills/autonomous-ai-agents/{codex-delegate,kiro-delegate}/SKILL.md` | Delegation skills |
| `~/.hermes/backups/2026-12-16/` | config.yaml, .env, cloudflared config backups |

## 5. Phases (report after each; wait for 「继续」; restarts separately confirmed)

### Phase 0 — Backup + go
1. `mkdir -p ~/.hermes/backups/2026-12-16 && cp -p ~/.hermes/config.yaml ~/.hermes/.env ~/.cloudflared/config.yml ~/.hermes/backups/2026-12-16/ && chmod 600 ~/.hermes/backups/2026-12-16/.env`
2. **User-run sudo steps (you execute; I don't have your password):**
   - `sudo chown hermes:hermes /data` (50 GB volume for memory) and `mkdir -p /data/openviking/{data,backups} /data/projects`
   - Optional later (Phase 6): `sudo usermod -aG docker hermes` (+ reboot or `sudo systemctl restart user@1002.service`)
3. **You supply (never in chat):** CF account ID, CF API token (Workers AI permission), OCI Object Storage bucket/namespace/region + S3-compatible credentials. Put them in `~/.openviking/ov.conf`/`.env`/rclone.conf by local edit; I can draft commands with `<placeholders>`.
4. Confirm hostname `memhub.shareasoneapp.com`; Docker choice C-now/A-now; install Codex+Kiro on VPS (yes).
5. Report.

### Phase 1 — OpenViking server (standalone, api_key, CF embedding)
1. `uv venv /data/openviking/venv --python 3.13`; `uv pip install --python /data/openviking/venv/bin/python "openviking>=0.5.0,<0.6"`. Verify `openviking-server --version`.
2. Pre-check CF endpoint: `curl -s -X POST "https://api.cloudflare.com/client/v4/accounts/$CF_ACCOUNT_ID/ai/v1/embeddings" -H "Authorization: Bearer $CF_API_TOKEN" -H 'Content-Type: application/json' -d '{"model":"@cf/baai/bge-m3","input":["hello 世界"],"encoding_format":"float"}'` → `data[0].embedding` length 1024. If model name/encoding rejected, fix before writing ov.conf (fallback options in D1).
3. Write `~/.openviking/ov.conf` (0600) per D1. `openviking-server doctor`; start; `curl 127.0.0.1:1933/health` + `/ready` → embedding ok.
4. Admin API (root key): create account `personal` + admin user `hermes` → user key into `~/.openviking/ovcli.conf` (0600). Verify no key → 401, user key → 200, `ov ls viking://` works. Write a probe memory via API/`ov` and search it (embedding loop proven end-to-end with CF).
5. systemd user unit `openviking-server.service` (enabled, Restart=on-failure); verify active, 127.0.0.1:1933 only.
6. Disk: `du -sh /data/openviking /data`, `/` unchanged (no wheel/model on `/`).
7. Rollback: disable unit, remove `/data/openviking`, `~/.openviking`. Report.

### Phase 2 — Hermes provider wiring
1. `hermes plugins install openviking` (Node bridge install).
2. `hermes memory setup` (PTY) → openviking → own server / existing `ovcli.conf` profile → `http://127.0.0.1:1933` + user key. Writes `memory.provider: openviking`, `memory.openviking.*`, `mcp_servers.openviking` loopback (trust full).
3. Verify `hermes memory status` → Provider openviking; diff config vs backup (mask secrets); `.env` key names only. Do not use `hermes openviking local …`.
4. Report; wait. **Phase 2b (confirmed):** `systemctl --user restart hermes-gateway.service`; resolve pending `hermes serve` pid 1448011 restart; verify `hermes mcp list`/`/reload-mcp` shows openviking tools. Fresh-session test: `mcp__openviking__remember` → `search`; built-in MEMORY/USER still injected. Report.

### Phase 3 — Cloudflare Tunnel exposure (memhub)
1. Add ingress `memhub.shareasoneapp.com → http://127.0.0.1:1933`; `cloudflared tunnel route dns 7427a197-9c90-43aa-8db5-da5a7a87b732 memhub.shareasoneapp.com`.
2. **Confirm restart** `cloudflared-hermes.service`; verify both hostnames.
3. External checks: `/health` 200; data API without key **401**; with user key 200; `/mcp` streamable HTTP handshake ok via `curl -N -H 'Accept: text/event-stream'`.
4. `/studio`: block via Cloudflare WAF or keep open only with key — decide and note. Report.

### Phase 4 — Codex CLI + shared memory
Install Codex CLI on VPS (npm global under hermes; device-code login), `codex --version`; OpenViking Codex plugin (`codex plugin marketplace add …`, `codex plugin add openviking-memory@openviking`), `plugin_hooks = true`, trust hooks, `/plugins` enabled; ovcli.conf shared; verify hook log + bidirectional fact test (Hermes↔Codex). Report.

### Phase 5 — Kiro CLI + shared memory
Install `kiro-cli`; device-code login; `~/.kiro/settings/mcp.json` (remote URL + X-API-Key or stdio proxy), steering file; verify `kiro-cli chat --no-interactive --require-mcp-startup "search OpenViking for <fact>"`; bidirectional test with Hermes. Report.

### Phase 6 — Hermes delegation + workspace + Docker
1. Skills `codex-delegate`, `kiro-delegate` (headless, read-only default, cwd `/data/projects/<repo>`, timeouts, no interactive prompts); INDEX.md update.
2. Clone the chosen work repo to `/data/projects/<repo>`; read-only verification ("what does scripts.lint run" answered by Codex); write test (create+delete temp file); approval gates per article 1.
3. Docker per Phase 0 choice: A → build sandbox image, `/workspace` + `/root` volume, seccomp profile, device-code login inside container; `docker exec` from skill. C → Codex built-in sandbox only; note gap. Report.

### Phase 7 — Evaluation RAG vs graph (Hindsight later)
Corpus + runner; OpenViking baseline; Hindsight deploy later (Docker, fixed bank, tunnel not Tailscale, console loopback only, never `down -v`); comparison report in `contexts/survey_sessions/openviking_vs_hindsight/`.

### Phase 8 — Backup to Oracle Object Storage + ops
1. Configure rclone OCI remote (S3 compat) with your keys; test `rclone lsd oci:`; bucket `memhub-backup`.
2. Backup script: `ov backup` (or tar of `/data/openviking/data` while quiesced) → gpg encrypt → `/data/openviking/backups/<date>/` → `rclone sync` to `oci:memhub-backup/…`; systemd user timer daily 03:30; retention (keep 7 daily + 4 weekly); log summary.
3. Restore drill: fetch latest, decrypt, `ov restore` into scratch workspace, verify a memory is readable; document RTO.
4. Health: optional 15-min cron `/ready` check; disk-guard covers `/`; add `/data` usage check. Update daily record, WORKSPACE.md, skills (`hermes-disaster-recovery`, new `openviking-memhub` skill).

## 6. Rollback
- OpenViking only: `systemctl --user disable --now openviking-server`; remove cloudflared ingress; `hermes memory off`; `hermes plugins remove openviking`; `hermes mcp remove openviking`; restore config/.env backup; restart gateway (confirmed). Data remains on `/data/openviking`.
- Codex plugin / Kiro mcp/steering / skills: remove files as listed. Docker: `sudo gpasswd -d hermes docker` (or revert sudoers file) + remove image/volume.

## 7. Risks / notes
1. CF OpenAI-compat `/ai/v1/embeddings` acceptance of `@cf/...` model names + float encoding — validated in Phase 1 step 2 before anything depends on it.
2. Embedding dimension/model create-only — settle on 1024d (bge-m3 recommended; qwen3-embedding-0.6b is the 1024d alternative).
3. Memory text leaves box to Cloudflare (embedding) and DeepSeek (extraction); OCI holds encrypted backup copies. If privacy later demands local embedding, switch provider + reindex.
4. Kiro remote-MCP support unverified → stdio proxy fallback; Kiro has no auto hooks (manual recall/retain via steering).
5. Codex plugin prerequisites (version ≥0.130/0.145, plugin_hooks, hook trust) — fallback MCP-only.
6. docker group = root-equivalent; don't expose docker socket; container image storage stays on `/` unless moved.
7. `/data` ownership currently root → Phase 0 chown is a hard prerequisite.
8. OCI Always Free is 20 GB combined; beyond = paid (~$0.0255/GB-mo Standard); use incremental/gpg/compressed backups.
9. Restarts (hermes-gateway, hermes serve, cloudflared, openviking-server) individually confirmed; cloudflared restart blips hermes hostname a few seconds.
10. `/health` is unauthenticated by design; protect data API with user key; consider blocking `/studio`.

## 8. Confirmed decisions (2026-12-16) & execution log

Decisions:
1. Embedding: `@cf/qwen/qwen3-embedding-0.6b`, dimension 1024.
2. Docker isolation: start with **C** (Codex built-in sandbox); revisit A (add `hermes` to docker group) later only if wanted.
3. OCI backup: bucket `memhub-backup`, client-side gpg encryption, retention 7 daily + 4 weekly, stay within Oracle Always Free (20 GB combined) — monitor and trim rather than incur charges.
4. CF credentials: user writes `CF_ACCOUNT_ID` + `CF_API_TOKEN` (Workers AI permission) into `~/.openviking/cf.env` (0600); never pasted in chat.

Execution log:
- **Phase 0 (2026-12-16 23:29) — backup done**: `~/.hermes/backups/2026-12-16/` (mode 700) holds `config.yaml` (sha256 922873716ec9abfa…), `.env` (522085379e39e917…), `config.yml` (f681533c139ac90c…), each mode 600, hashes match originals.
- **Phase 0 blockers pending user action**: (a) `sudo chown hermes:hermes /data` (still root:root 755, not writable by hermes); (b) create `~/.openviking/cf.env` with CF account id + token.
- **Phase 1 (2026-12-16 23:39) — OpenViking server up**:
  - User completed `/data` chown and `~/.openviking/cf.env` (0600).
  - `uv venv /data/openviking/venv --python 3.13` (Python 3.13.14) + `uv pip install "openviking>=0.5.0,<0.6"` → **openviking-server 0.5.9**; no local embedding wheel/model (CF remote embedding).
  - CF probe OK: `POST .../accounts/<id>/ai/v1/embeddings` with `model=@cf/qwen/qwen3-embedding-0.6b`, `encoding_format=float` → vector length 1024.
  - `~/.openviking/ov.conf` (0600): 127.0.0.1:1933, `auth_mode: api_key` + random root key (43 chars), workspace `/data/openviking/data`, embedding openai/CF qwen3-embedding-0.6b/1024/float, vlm deepseek-v4-flash @ api.deepseek.com, `memory.session_auto_commit.enabled: true`.
  - Unit `~/.config/systemd/user/openviking-server.service` (enabled, Restart=on-failure, `OPENVIKING_PUBLIC_BASE_URL=https://memhub.shareasoneapp.com`); active, listening 127.0.0.1:1933 only; `/health` 200 ok auth_mode api_key; `/ready` status ready (agfs/vectordb/api_key_manager/embedding all ok; ollama not_configured).
  - Admin API created account `personal` / user `hermes` (role admin) → user key saved in `~/.openviking/ovcli.conf` (0600, with root key for `ov --sudo`); probe: no key → 401, user key → 200, `ov health` Connected/Healthy.
  - `ov add-memory` probe → extracted to `viking://user/hermes/memories/events/2026/12/16/memhub_acceptance_probe.md`; `ov find` returns it (score 0.787) → CF embedding + DeepSeek VLM loop verified.
  - Disk: `/data/openviking` 1023M (venv 1014M, data 8.5M), `/data` 3% used; `/` 72% (was 74% before `uv cache clean` freed 854M; cache was in ~/.cache/uv on `/`).
- **Phase 2 (2026-12-16 23:43) — Hermes provider wired, not restarted yet**:
  - `hermes plugins install openviking --yes-deps --enable` → plugin 3.0.2 installed at `~/.hermes/plugins/openviking`, `memory.provider: openviking` set by installer; installer skipped Node deps → `npm install --omit=dev` in plugin dir installed `@openviking/hermes-plugin` 3.0.2 bridge (node_modules).
  - Wired via the plugin's own helpers (`_link_ovcli_profile` + `_save_mcp_config` + `save_config`, equivalent to choosing "existing OpenViking profile"): `memory.openviking = {use_ovcli_config: true, recall_scope: shared}`, `~/.hermes/.env` gained `OPENVIKING_API_KEY` (user key; only OPENVIKING_* entry), `mcp_servers.openviking = {url: http://127.0.0.1:1933/mcp, headers: {X-API-Key: ${OPENVIKING_API_KEY}, Authorization: Bearer ${OPENVIKING_API_KEY}}, trust: full}`.
  - Chose `recall_scope: shared` directly instead of the wizard's "Shared Agent" preset, so Hermes' `group_sessions_per_user=true` (Telegram group session behavior) is untouched.
  - `hermes memory status` → Provider openviking, `available ✓`, endpoint 127.0.0.1:1933, ok (no key/secret printed).
  - Not restarted yet: Phase 2b `systemctl --user restart hermes-gateway.service` + pending `hermes serve` pid 1448011 restart awaits user confirmation.
- **Phase 2b (2026-12-16 23:52) — fresh-session acceptance PASS; live gateway restart left to user shell**:
  - `hermes mcp test openviking` → Connected, 28 tools discovered.
  - Fresh one-shot `hermes chat -q` (new process, loads new config): provider + `mcp__openviking__*` tools active; remember → find returned `viking://user/hermes/memories/events/2026/12/16/Hermes_会话成功加载_OpenViking.md` (score 0.818 via `ov find`). Session id `local-15275a5d…`.
  - The terminal guard blocks gateway restart commands (and referenced scripts) from inside the gateway process; this chat itself is served by `hermes-gateway.service` (pid 2355459), so restart must be run by the user in an external shell: `hermes gateway restart` (or `systemctl --user restart hermes-gateway.service`). Pending `hermes serve` pid 1448011 still active (desktop SSH serve, log updated 23:46) — not killed; desktop reconnect / relaunch will clear its restart reminder.
- **Phase 2c (2026-12-17 12:29) — user ran the gateway restart**: gateway now MainPID 2539160 (active since 2026-12-16 23:49:49); new turn carries OpenViking injected context → provider live in gateway. `hermes serve` pid 1448011 still present.
- **Phase 3 (2026-12-17 12:30) — tunnel live at memhub.shareasoneapp.com**:
  - Ingress added to `~/.cloudflared/config.yml` (`memhub.shareasoneapp.com → http://127.0.0.1:1933`), DNS CNAME added to tunnel `7427a197-…` (resolves to CF IPs), `cloudflared-hermes.service` restarted (user-confirmed) → MainPID 2696715, 4 CF connections (sin*).
  - External checks: `/health` 200 `{status:ok, healthy:true, version:0.5.9, auth_mode:api_key}`; data API no key **401**, with user key **200**; `POST /mcp` initialize no key **401**, with key **200 `text/event-stream`** (protocolVersion 2025-06-18, tools/prompts/resources); `/studio` returns 200 static HTML (SPA; APIs need key).
  - Note: Cloudflare Browser Integrity Check returned **403 error 1010** for `Python-urllib/3.14` UA on both hostnames; curl/node/browser/`openviking-memory-hermes/3.0.2` UAs pass (use curl for probes; consider CF WAF skip-BIC rule for hostname if a real client is blocked).
- **Native memory import (2026-12-17 13:02) — Hermes MEMORY.md/USER.md → OpenViking**:
  - Backups: `~/.hermes/backups/2026-12-17/{MEMORY.md,USER.md,openviking_soul_default.md}`.
  - Split on `§` lines: MEMORY.md 14 blocks, USER.md 15 blocks. Writes via `POST /api/v1/content/write` (user key, wait=true), all 200: block 0 (SOUL 核心行为准则) → `viking://user/hermes/memories/soul.md` (replaced default seed); remaining 13 MEMORY blocks → `memories/patterns/mem_<hex>.md` (matches plugin mirror map memory→patterns); 15 USER blocks → `memories/preferences/mem_<hex>.md` (user→preferences).
  - Manifest: `~/.hermes/openviking/import_hermes_memory_2026-12-17.json` (uri, sha1, chars per entry); script kept in scratch `import_hermes_memory.py`.
  - Verified: `../patterns` 13 files, `../preferences` 15 files; `ov find` hits exact files at rank 1 (Aerolink 0.899, IBKR/Tiger 0.917, firewalld 0.852, 用友BIP/CTD 0.915); `ov status` healthy, 0 errors. Note: imported files are not in the mirror registry, so future edits of these built-in entries won't auto-update OpenViking copies (new native memory writes still mirror live).
