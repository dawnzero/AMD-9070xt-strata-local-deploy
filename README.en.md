# A Beginner's Local LLM Deployment Journey: Running Strata + Qwen4-35B-A3B on an AMD RX 9070 XT (16 GB VRAM) NAS

[中文](README.md) | **English**

> Recorded on the night of 2026-12-31, checked on the actual NAS box.
> These are personal study and deployment notes, sanitized: **all LAN IPs, Tailscale addresses, hostnames, usernames, UID path segments, API keys, proxy node and subscription details have been removed or replaced with placeholders**. Model weights and scripts are not included in this repository.
> Disclaimer: quantized / community fine-tuned models mentioned here are recorded for personal research and study only. This is not an endorsement of bypassing any safety mechanism; follow model licenses and local laws when deploying and using them.

---

## 0. TL;DR

1. **Hardware dictates architecture.** Xeon W-2223 (4C/8T, DDR4-2666) + 62 GiB RAM + AMD RX 9070 XT 16 GB (gfx1201 / RDNA4). With 16 GB of VRAM and DDR4, Strata's "experts resident in RAM + selective streaming" is the only architecture that runs fast; engines that shove the whole model into GTT (HRX-Loom, etc.) deliver single-digit tok/s.
2. **Current numbers.** Engine q4_lite 0.1.99 (v0.2.47) + a Qwen4-35B-A3B IQ3_S-class package (~31 GB) + 262144 ctx + KV q4_0 + `STRATA_ATTN_LANECELL=0` + `--spec 2` + vision on → official benchmark: chat 69.5 / agent 84.6 tok/s, 38K prefill 963 tok/s.
3. **Engine versions are a minefield.** 0.1.85 / 0.1.89 / 0.1.93 / 0.1.94 / 0.1.97 each had known issues on gfx1201. Always A/B the new version on port 8091 with an identical config, switch production only after it passes, and keep the old unit for rollback.
4. **Downloading.** ModelScope direct + aria2 `-x16 -s16 -k1M --file-allocation=none` (68 MiB/s, ~4 minutes for 17 GiB); repos not mirrored on ModelScope go through hf-mirror with the same aria2 flags (24–30 MiB/s). **No single-thread downloads, no proxy for big models, no preallocation.**
5. **Tuning conclusion (this A/B round).** Single-run noise for the same config is ±15–20%. `--spec 3/4`, `--prefill 8192/16384`, `--kv-grow`, `--expert-cache-cpu-order` and several env vars showed no gain beyond noise. **Production config was left untouched: `--spec 2` + `--prefill auto`.**

---

## 1. Current state

| Item | Value |
|---|---|
| systemd unit | `strata-uncensored.service`, active, ready ~2 min after restart |
| Process tree | control `server.py` (HTTP, :8090) → engine `/vol1/tmp/engines-q4lite-0199/strata` → vision child `strata-vision-hip` |
| Control version | terminal bundle **0.1.75.2** (working dir `~/.local/share/strata/terminal/0.1.75.2`, pinned by the unit's WorkingDirectory) |
| Engine version | q4_lite **0.1.99** (v0.2.47, from `strata --version`) |
| Model | `qwen4-uncensored-ad-iq3s` (community fine-tune of Qwen4-35B-A3B, **IQ3_XXS**, 262144 ctx, KV resident 32768) |
| /health | `status ok, loaded true, images true, api_key true, max_context 262144` |
| Bind address | `<Tailscale-IP>:8090` (Tailscale IP, **not 0.0.0.0** → `<LAN-IP>:8090` is unreachable) |
| VRAM | 16.11 / 17.09 GB (94%), GPU 34–36 °C, utilization 3% |
| System RAM | 62 GiB total, 35 GiB used, 26 GiB available; swap untouched |
| Recent sample | 29.6 tok/s on a short request (10 tokens generated, drafts 4/5 accepted), expert cache 91.7%, KV 95% resident in VRAM |
| Log | `/vol1/tmp/data/qwen4-iq3s.engine.log` (10 MB, appended continuously) |
| Config | `/vol1/tmp/data/qwen4-iq3s.json` (live, **contains the api_key field — never share it**) |
| Monitor UI | `http://<Tailscale-IP>:8090/` (API Monitor; key-protected endpoints under /api-monitor) |

## 2. The hardware baseline

- Xeon W-2223 (4 cores / 8 threads, DDR4-2666) + 62 GiB RAM
- AMD RX 9070 XT 16 GB (gfx1201 / RDNA4)
- Conclusion: on a 16 GB VRAM + DDR4 box, **Strata's "experts resident in RAM + selective streaming" is the only architecture that runs fast**; engines that dump the whole model into GTT (HRX-Loom etc.) only reach single-digit tok/s.

## 3. Timeline from zero to now

| Date | Event | Key numbers |
|---|---|---|
| 11-25 | First deploy via fnOS App (engine 0.1.62 CUDA) | Failed: Inkling-2-Mini SQ-10 .strata unsupported |
| 11-25 ~ 12-07 | Switched to standalone Terminal 0.1.75.2 (outside the App), Qwen4-Compact online on :8080 | decode 72, prefill 3000 |
| 12-01 | Cloned the official Strata repo to `/vol1/docker/Strata`, tried the Docker image route | — |
| 12-07 | Tuning: dropped MTP (+57% decode), LimitMEMLOCK, thinking/sampling | 16/20 on a 20-question set |
| 12-08 | Inkling-2-Mini SQ-15 test; community fork engine (jordan01236 patch) UD-Q4_K_XL + MTP online on :8090 | decode 5.2 → 62.3 (12x); fork decode 22–62, prefill 700–908 |
| 12-12 | Fork A/B: kept spec 2; rebuilt trunk40 + switched to official engine 0.1.76 | spec2 +23% (39 → 48); official 51.1, prefill +9–11% |
| 12-13 ~ 14 | Official engine 0.1.76 → 0.1.79 (via self-hosted proxy, 372 MB in 30 s); discovered LANECELL=0 | decode +17%; LANECELL=0: prefill 2x, decode +30~47% |
| 12-15 ~ 16 | Applied LANECELL=0 + GRID_PAD=1; switched to Uncensored-AD-Q4_K_M, created the strata-uncensored unit (q4_lite 0.1.83 + spec 2) | 55K decode +70~90%, chat +21~23%; Q4_K_M decode 37–45 |
| 12-19 ~ 20 | Deployed IQ3_S (31 GB) | short decode 50 / 72 (+31~42%) |
| 12-23 ~ 27 | Upstream watch: 0.1.93 / #12010 risk; dual V100 evaluation (not executed); Muse Glimmer 1.5 30B deploy (0.1.94 + DFlash drafter) | Glimmer chat 142 but agent 63–79, lost to Qwen4; never became main |
| 12-20 | 256K vs 128K A/B (256K no penalty); 512K trial (later reverted to 256K) | 512K: short write −10~15%, 38K decode −22~36% |
| 12-28 | KV int8 → q4_0; persisted LANECELL=0; cleaned up old manual processes so systemd owns 8090; decided Qwen4 stays main | q4_0: chat +15.5%, agent +12.6%, 4K 340.4; short decode 40.4 |
| 12-29 | HRX-Loom Docker trial (PLE quant type incompatible / 32 GB exceeds VRAM → 4.25 tok/s); verdict: streaming-expert architecture is right | — |
| 12-30 | Engine 0.1.83 → 0.1.97 → 0.1.98; enabled Vision (CPU reader, mmproj-BF16, gpu:false) | 0.1.97: short decode 73.8 (+21%), chat 71.2 (+25%); 0.1.98 fixed the 140K cliff, 150K decode 69–72; vision cold 1.4 s / warm 0.4 s |
| 12-31 early | NemoChonk-Nano-95B attempt: engine 0.1.97 + IQ2_XXS GGUF + DMTP5 | long-context 48–78 (others) vs 17.8–30 (own test); all four pack sources failed → **not deployed**, left on disk |
| 12-31 | Disk cleanup 97% → 85% (removed Q4_K_M 36G + Glimmer×3 41G + NemoChonk duplicates 28G + .part 12G); re-downloaded Compact pack | — |
| 12-31 night | Engine 0.1.98 → **0.1.99** (v0.2.47, via self-hosted proxy + sha256 check; A/B on 8091 with identical config before production) | 38K prefill 963 vs 788 (**+22%**, consistent across two runs); decode flat; vision binary upgraded with the package |
| Now | Engine 0.1.99 + model qwen4-uncensored-ad-iq3s (262144 ctx) + KV q4_0 + LANECELL=0 + spec 2 + vision on | official benchmark chat 69.5 / agent 84.6 tok/s |

## 4. Detours worth avoiding

- **Engine versions are a minefield.** On a 16 GB gfx1201: 0.1.85 had a 140K context cliff; 0.1.89 lost 25% decode in RAM mode; 0.1.93 hung on deep context; 0.1.94 auto-shrunk caches; 0.1.97 had issue #879 (non-finite values). Every upgrade needs A/B + symptom monitoring (page fault / stall / NaN) and a same-config A/B on 8091 before switching production.
- **Don't use `cdn.gh-proxy.org` for engine packages** (corrupt); use your own proxy instead. Model weights go direct from ModelScope; repos that ModelScope doesn't have go through hf-mirror + aria2 `-x16` (**never single-thread**, which only gets 2.7 MB/s; the old note "hf-mirror big files are dead" is obsolete — see §6).
- **Never run two 8090 services at once.** Stop the old unit before upgrading; roll back to the old unit on failure (keep disabled official/fork units + config bak).
- **NemoChonk's official .strata pack does not work on Linux gfx1201** (all four sources tried; Windows-HIP-only).
- **HRX-Loom / whole-model GTT engines are not viable on this box** (DDR4-2666 + 16 GB).
- **The Docker route (strata-hrx) is kept but not primary**; only needed if fnOS glibc 2.36 can't run a new engine.

## 5. Deviations / risks observed on site (decide yourself whether to address)

1. **The service is not named `strata`.** `strata.service` does not exist; the active unit is `strata-uncensored.service`, the other five (official / fork / qwen4 / balanced / inkling) are disabled spares.
2. **Autostart is enabled** via `systemctl enable strata-uncensored.service`, creating a symlink under `default.target.wants`; `is-enabled` = enabled. Note the service binds a Tailscale IP, while Tailscale is a fnOS app (`tailscaled` is not a systemd unit), so if `tailscale0` isn't up at boot the first bind fails; the unit's `Restart=always` / `RestartSec=5` retries automatically. The other five spares remain disabled.
3. **Control layer lags behind the engine.** The engine is already 0.1.99, but the unit's WorkingDirectory still points at the old terminal dir `terminal/0.1.75.2` (BUNDLE.json version=0.1.75.2); `terminal/0.1.99` is installed and `current -> 0.1.99`. So the `server.py` launched by systemd is the old version — upgrading the terminal does not take effect automatically. Also the config's `cwd` says `components/control/0.1.77`, inconsistent with the unit's WorkingDirectory.
4. **Listens on the Tailscale address only**: `--host <Tailscale-IP>`; LAN `<LAN-IP>:8090` can't connect. Rebind to `0.0.0.0` if LAN access is needed (mind the security implications).
5. **The API key is on the process command line** (the unit expands `$(cat ~/.strata.key)` into argv), visible in `ps` / `systemctl status` / journal (not shown here). Consider switching to `EnvironmentFile=`.
6. **94% VRAM usage** is by design (kv-resident 32768 + resident-budget 39.5 GiB), but headroom is thin; watch out for batch concurrency / long context.

## 6. Download channels (measured on the NAS, night of 2026-12-31)

> Test target: UD-IQ3_S shards of `unsloth/Qwen4-35B-A3B-GGUF` (32 MB range unless noted). Every speed states its concurrency: the gap between single-stream and concurrent is bigger than the gap between mirrors (community says the same).

### 6.1 Measured ranking

| Channel | Single-thread curl | aria2 multi-thread | Verdict |
|---|---:|---:|---|
| **ModelScope direct** | 40.6 MB/s | x8 68 / x16 68 MiB/s (~4 min for 17 GiB) | ✅ First choice; spends no proxy quota; `unsloth` repo sha256 matches HF (UD3.5 already synced) |
| **hf-mirror.com direct** | 2.7 MB/s | x8 11–13 / x16 24 / two shards x16 -j2 ≈ 30 MiB/s total | ✅ Second choice: repos ModelScope lacks (SC117, AtomicChat) only live here — must be multi-threaded |
| huggingface.co direct | rc=7, unreachable | — | ❌ Unusable |
| Self-hosted proxy (HY2) → HF / OVH / CF | 0.24–0.36 MB/s (latency 640 ms, was 320 ms the day before) | — | ❌ Degraded that night; only fit for ~400 MB engine packages; a 17 GB model would take ~20 hours and eat the proxy quota |
| www.modelscope.ai | Reachable (302) | untested | Backup domain (Strata's built-in third source) |
| OpenI (BAAI) | 404 for this repo | — | Unusable |

### 6.2 Rules

1. **Test reachability before speed**: `curl -sL -r 0-1048575 -o /dev/null -w "%{http_code} %{size_download}\n" URL` → `000` / 0 bytes means the channel is dead (DNS/concurrency won't help); `206` means it's a bandwidth/concurrency problem.
2. **Weights first from ModelScope + aria2.** For community uncensored / Strata packages, check ModelScope first (API `/api/v1/models/<repo>/repo/files` returning "record not found" means absent), then fall back to hf-mirror + aria2.
3. **Fixed aria2 flags**: `-x16 -s16 -k1M --file-allocation=none -c --disk-cache=64M`. The default `-k 20M` is the sneakiest slowdown (aria2's own test: for a 50 MB file, `-k1M` is 5.4x faster than `-k20M`). Standard aria2 caps `-x` at 16; higher is pointless. For multi-file, `-j2~4` helps a bit (measured two shards x16 -j2 ≈ 30 MiB/s vs single file x16 24 MiB/s). On ModelScope, x8 and x16 both hit 68 MiB/s — already near the link ceiling.
4. **Never preallocate**: always `--file-allocation=none` (source of an earlier "false completion" on the Compact pack). On HDD / network disks `prealloc` also writes tens of GB upfront; avoid `falloc` too.
5. **Integrity**: shard names must not change and must stay in the same directory; after download run `sha256sum` against the HF API `lfs.oid` or the repo's `SHA256SUMS.txt`. Check free disk before pulling a ~30 GB package plus a ~20 GB prepared copy.
6. **The self-hosted proxy is for small files only** (engine and terminal packages); its monthly quota is limited — never use it for models.

### 6.3 Command templates

```bash
# Official UD3.5 GGUF (ModelScope, ~4 min / 17 GiB)
aria2c -x16 -s16 -k1M --file-allocation=none --disk-cache=64M -c -d /vol1/AI/dl \
  -Z "https://modelscope.cn/models/unsloth/Qwen4-35B-A3B-GGUF/resolve/master/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf" \
     "https://modelscope.cn/models/unsloth/Qwen4-35B-A3B-GGUF/resolve/master/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00002-of-00002.gguf"

# Uncensored / Strata packages (hf-mirror, ~12–25 min / 20 GiB)
aria2c -x16 -s16 -k1M --file-allocation=none --disk-cache=64M -c -d /vol1/AI/dl \
  "https://hf-mirror.com/SC117/Qwen4-35B-A3B-abliterated-Strata/resolve/main/<filename>"
```

(The `modelscope` CLI also works: supports `--local_dir` and resuming.)

### 6.4 Strata's built-in source switching (supported since terminal 0.1.99 — no hand-built URLs)

- `~/.local/share/strata/terminal/0.1.99/tools/download_source.py`: options `auto | huggingface | modelscope | hf-mirror` (aliases ms / hf / hf_mirror), stored in `~/.config/strata/download-source.json`. Current value on this box: `{"download_source": "modelscope"}`.
- Priority: per-run `--source` / `STRATA_SOURCE` > saved value > `auto`. `auto` measures 4 connections × 8 MB range against both HF and ModelScope (5 s cap) and only picks ModelScope if it's 1.5x faster; mid-download it switches sources if the primary drops below 0.3x of the secondary (and > 1 MiB/s). Official docs say ModelScope support since 0.2.28 and a GUI switch since 0.2.29.
- How to change: `~/.local/share/strata/terminal/current/bin/strata setup --set-source modelscope`; per-task `strata downloads source <id> modelscope|auto|huggingface`.
- **Only covers officially SHA-256-pinned files**: `data/qwen4-sources.json` lists Qwen4-35B-A3B Compact/Balanced/Ultra `.strata`, PLE tables, MTP/Vision/Loop, tokenizer (byte-identical across HF + modelscope.ai + modelscope.cn). **SC117 / AtomicChat uncensored builds are not in the list** — Strata won't fetch them from ModelScope for you; use §6.3 + local import.
- Engine/control updates also have source switches: `strata update --mirror URL`, `STRATA_UPDATE_MIRROR`, `STRATA_UPDATE_SOURCE=auto|official|mirror|custom`, `STRATA_UPDATE_FEED` (falls back to the `update_*` fields in download-source.json).
- ⚠️ **Do not hang a local HTTP proxy in front of Strata downloads**: Strata's network layer reuses one CONNECT tunnel per proxy address; after HF 302s to the Xet CDN the request gets pushed back into the huggingface.co tunnel and the signed query is dropped by a 301 → `403 needs access` or ModelScope 404 (upstream issue #11589, desktop 0.2.42 / control 0.1.94). For speed pick modelscope in `download-source`; don't export `HTTPS_PROXY`.

### 6.5 Other community acceleration tricks evaluated (2026-12)

| Method | Assessment |
|---|---|
| `hfd.sh` + aria2c (start with `-x4 -j2`) | Essentially a curl+aria2 wrapper; nice for repo-level batch downloads and re-fetching only missing/wrong-size files. No `hf` CLI here; calling aria2c on direct URLs is more controllable |
| `hf download` + `HF_ENDPOINT=hf-mirror` + `HF_HUB_DISABLE_XET=1` | New hf CLI uses Xet by default; Xet writes fragmented concurrent chunks (bad for HDD — need `HF_XET_RECONSTRUCT_WRITE_SEQUENTIALLY=1` or DISABLE_XET) and has a known bug: returns 0 leaving `.incomplete`. Don't install unless needed |
| `hf_transfer` / `HF_HUB_ENABLE_HF_TRANSFER` | Deprecated upstream, replaced by hf-xet — don't use |
| Multi-threaded direct `huggingface.co` | Xet signed URLs are bound to byte ranges; aria2 multi-range gets 403 (reported repeatedly). HF direct is unreachable here anyway |
| Cloudflare R2 / S3 cache layer | Not an accelerator — it's "store a verified copy in your own bucket". No single-box benefit |
| Xunlei / 115 / Quark offline | No cache for new HF GGUF, can't instant-transfer. Only useful for distribution after download |
| fnOS bundled aria2 plugin / AriaNg | Works, but edits to `aria2.conf` may roll back on restart and `file-allocation=none` doesn't apply over RPC (aria2 #1851); use a community fpk or `p3terx/aria2-pro` for a WebUI; CLI aria2c is simplest |
| OpenI (BAAI) | 404 for this repo |

### 6.6 References

- Strata download-source docs: https://strata.org.cn/download-source.html
- Local implementation: `terminal/0.1.99/tools/download_source.py`, `data/qwen4-sources.json`, `strata downloads/update/setup --help`
- hf-mirror / ModelScope measurements: https://fluxbbs.com/hf-mirror-modelscope-model-download-guide
- aria2 official tuning tests: https://aria2.org/guides/speed-optimization
- HF forum on Xet resume: https://discuss.huggingface.co/t/download-resume-possibility/180468
- Strata proxy 403: #11589 (desktop 0.2.42 / control 0.1.94)

## 7. Engine tuning A/B experiments (early 2027-01-01, on the NAS)

> Goal: single-variable tests following community suggestions — `--spec`, `--prefill`, `--kv-grow`, `--expert-cache-cpu-order`, `STRATA_SPEC_COST`, `STRATA_ARENA_PIN_GIB`, `STRATA_PREFILL_CPU_SHARE`.
> Method: stop production `strata-uncensored` → for each arm, start control + engine on :8091 with a **copy of the production config** (vision off, `--expert-profile`/`-save` pointed at a copy of `profile.bin`, production profile untouched) → run bench → kill → next arm → auto-restore production at the end.
> Bench: 2 warmups + 5 short-write requests (max 900) + 2 38K-token prefill questions (400-word random text + a passphrase, max 512) + 3 agent questions with 4 tool definitions (max 384). tok/s is client-side streaming timing; changing config = restarting the engine (~2.1 min load).

### 7.1 Key methodology finding: single-run noise is ±15–20%

The same config (spec 2) across sessions: short decode median **60.2–77.6** tok/s, 38K prefill **786–967**, post-38K decode **18–39**, agent **35–91**. Hardest evidence: the `kvgrow` arm was actually a no-op (engine log: `--kv-grow is off (--kv-resident is active)`, since production already used `--kv-resident 32768`), yet it measured short decode 75.0 and post-38K decode 47.2 — the same magnitude as spec4's "advantage". **Conclusion: a single 2.5-minute bench cannot resolve differences below 15%; any future switch needs alternating paired rounds (ABBA…) of at least 3 rounds, plus request-level logs (drafts accepted, cache hit rate) as a cross-check.** Also, the control layer's conversation cache handles agent questions after a 38K prompt as "side requests" in place, so agent numbers are inherently noisy.

### 7.2 Round 1: single-variable sweep (11 arms, chronological)

| Arm | Short decode median | 38K prefill | Post-38K decode median | Agent median | Notes |
|---|---:|---:|---:|---:|---|
| base (spec 2, production config before start) | 63.3 | 964 | 25.8 | 71.9 | first session |
| spec4 | 78.9 | 964 | 33.8 | 64.8 | |
| spec3 | 73.1 | 965 | 30.5 | 58.2 | |
| prefill 8192 | 65.1 | **701** | 26.8 | 42.5 | ❌ prefill −27% |
| prefill 16384 | 68.8 | **867** | 37.3 | 55.9 | ❌ worse than auto |
| kv-grow | 75.0 | 967 | 47.2 | 67.3 | ⚠️ no-op (overridden by kv-resident) |
| expert-cache-cpu-order | 74.4 | 845 | 38.5 | 68.2 | prefill low |
| STRATA_SPEC_COST=0 | 76.4 | 967 | 27.9 | 63.3 | |
| STRATA_ARENA_PIN_GIB=13 | 71.4 | 961 | 34.1 | 65.4 | |
| STRATA_PREFILL_CPU_SHARE=0 | 74.0 | 964 | 34.1 | 76.1 | |
| base2 (closing re-test of spec 2) | 60.2 | 861 | 28.9 | 50.1 | same config back at the low end |

All arms had empty `engine_errors` (no illegal memory access / NaN / page fault / stall). The prefill regression of `--prefill 8192/16384` was highly consistent across runs (701/698, 867/861) — the only definitive conclusion beyond noise: **keep `--prefill auto`** (on 0.1.99 + gfx12, auto picks up to 32768 chunks).

### 7.3 Round 2: spec 2 vs spec 4 (4 alternating paired rounds, lite bench, 1 38K question per session, same prompt within a round)

| Round (order) | spec2 short median | spec4 short median | Δ(spec4−spec2) | spec2 post-38K | spec4 post-38K | 38K prefill |
|---|---:|---:|---:|---:|---:|---|
| r1 (2→4) | 74.9 | 73.4 | −1.5 | 32.3 | 26.0 | 963.1 / 964.0 |
| r2 (4→2) | 77.6 | 77.1 | −0.5 | 38.8 | 26.4 | 964.2 / 965.1 |
| r3 (2→4) | 77.0 | 74.4 | −2.6 | 35.4 | 33.8 | 962.9 / 961.9 |
| r4 (4→2) | 77.5 | 74.3 | −3.2 | 27.5 | 28.6 | 961.4 / 962.3 |
| **Mean** | **76.8** | **74.8** | **−1.95 (~−2.5%, negative in 4/4 rounds)** | **33.5** | **28.7** | 963 flat |

Conclusion: **spec 4 gives no benefit on 0.1.99 + this 16 GB gfx1201 + IQ3_XXS + kv-resident; consistently ~2.5% slower across 4 rounds**, with fewer short outputs and no edge in post-38K decode. The community's "spec4 +16%" on 0.1.84 does not generalize to this version/config. **Production keeps `--spec 2`.**

### 7.4 Final decision and state

- **Production config untouched**: `args`/`env` identical item by item to the pre-experiment snapshot (`--spec 2`, `--prefill auto`, no `--kv-grow`, no new env vars), vision still on, profile still pointing at the production file (tests used a copy and never overwrote it).
- Production auto-restored after the experiment: `strata-uncensored.service` active, 8090 `/health` `status ok / loaded true / images true`, new engine process up.
- Discarded: `--prefill 8192/16384` (measured regression), `--kv-grow` (ignored due to conflict with `--kv-resident`), `--expert-cache-cpu-order` (prefill 845 on the low side), `STRATA_SPEC_COST=0` / `ARENA_PIN_GIB=13` / `PREFILL_CPU_SHARE=0` (within noise, no mechanism), `--spec 3/4` (slightly slower in paired rounds).
- What's left are non-flag levers: switching to UD3.5 weights (10–20% fewer thinking tokens — a model swap, not tuning) or a DFlash2 drafter (slightly loses to MTP on the 9070 XT, and needs download + packing + long tests). At the engine-flag level this box is at the local optimum for the current version and platform.

---

## 8. Eight reusable lessons

1. **Pick the architecture before tuning flags.** When VRAM is short, moving to an "experts resident + streaming" engine beats any flag (the 12-08 fork engine took decode from 5.2 to 62.3).
2. **Always A/B an upgrade.** Validate on 8091 with the same config, switch 8090 only if it passes, keep the old unit disabled for rollback.
3. **Read engine logs, not vibes.** `drafts accepted`, `expert cache hit rate`, `prompt tokens … read` tell a real win from noise.
4. **A single benchmark run lies.** Same config swings ±15–20%; use paired alternating rounds, ≥ 3, before concluding.
5. **Download in three steps**: test reachability (HTTP 206), pick the mirror, then tune concurrency; aria2 flags fixed to `-x16 -s16 -k1M --file-allocation=none`.
6. **No preallocation, no single thread, no proxy for big models** — and always verify SHA-256.
7. **Disk is a hidden bottleneck.** At 97% full, deleting old weights was the only way to make room; budget the prepared copy before pulling a 30 GB package.
8. **Records beat memory.** Keep the timeline, every conclusion's numbers, and config snapshots on file — they save you during rollback.

## 9. License & credits

- Shared under CC BY 4.0; please credit the source and link when reposting.
- Thanks to the Strata engine author and community, Unsloth (UD quants), ModelScope / hf-mirror for the download channels, and everyone who published real measurements in GitHub / Hugging Face discussions.
- Third-party names, models and tools mentioned belong to their respective authors.
