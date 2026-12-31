# 小白的本地部署之路：AMD RX 9070 XT + 16 GB 显存 NAS 跑 Strata + Qwen4-35B-A3B 实战记录

**中文** | [English](README.en.md)

> 记录截止：2026-12-31 深夜（NAS 实机检查）。
> 本文为个人学习与部署笔记，已脱敏：**内网 IP、Tailscale 地址、主机名、用户名、路径中的 UID、API Key、代理节点与订阅信息均已移除或替换为占位符**。模型权重与脚本不在本仓库内。
> 免责声明：文中提到的量化/社区微调模型仅用于个人研究与学习记录，不代表鼓励绕过任何安全机制；部署与使用请遵守模型许可证与你所在地的法律法规。

---

## 0. 先看结论（TL;DR）

1. **硬件决定架构**：Xeon W-2223（4 核 8 线程，DDR4-2666）+ 62 GiB RAM + AMD RX 9070 XT 16 GB（gfx1201 / RDNA4）。在 16 GB 显存 + DDR4 的机器上，Strata 的「专家常驻内存 + 选择性流式」是唯一跑得快的路线；把整个模型丢进 GTT 的引擎（HRX-Loom 等）只有个位数 tok/s。
2. **当前成绩**：引擎 q4_lite 0.1.99（v0.2.47）+ Qwen4-35B-A3B IQ3_S 级量化整包（约 31 GB）+ 262144 ctx + KV q4_0 + `STRATA_ATTN_LANECELL=0` + `--spec 2` + vision 开 → 官方基准 chat 69.5 / agent 84.6 tok/s，38K prefill 963 tok/s。
3. **引擎版本是雷区**：0.1.85 / 0.1.89 / 0.1.93 / 0.1.94 / 0.1.97 在 gfx1201 上各有前科，每次升级必须先在 8091 同配置 A/B，通过再切生产，并保留旧 unit 做回滚。
4. **下载**：ModelScope 直连 + aria2 `-x16 -s16 -k1M --file-allocation=none`（68 MiB/s，17 GiB 约 4 分钟）；ModelScope 没有的仓库走 hf-mirror + 同样参数（24–30 MiB/s）。**别单线程、别用代理下大模型、别预分配**。
5. **调参结论（本次 A/B）**：同一配置单次运行噪声 ±15–20%；`--spec 3/4`、`--prefill 8192/16384`、`--kv-grow`、`--expert-cache-cpu-order` 及若干环境变量都没有超过噪声的收益，**生产配置零改动，保持 `--spec 2` + `--prefill auto`**。

---

## 1. 当前实况

| 项 | 值 |
|---|---|
| systemd 单元 | `strata-uncensored.service`，active，重启后约 2 分钟就绪 |
| 进程结构 | control `server.py`（HTTP，:8090）→ 引擎 `/vol1/tmp/engines-q4lite-0199/strata` → vision 子进程 `strata-vision-hip` |
| control 版本 | 终端包 **0.1.75.2**（运行目录 `~/.local/share/strata/terminal/0.1.75.2`，由 unit 的 WorkingDirectory 钉死） |
| 引擎版本 | q4_lite **0.1.99**（v0.2.47，`strata --version` 实测） |
| 模型 | `qwen4-uncensored-ad-iq3s`（Qwen4-35B-A3B 社区微调版 **IQ3_XXS**，262144 ctx，KV resident 32768） |
| /health | `status ok, loaded true, images true, api_key true, max_context 262144` |
| 绑定 | `<Tailscale-IP>:8090`（Tailscale IP，**不是 0.0.0.0** → 局域网 `<LAN-IP>:8090` 不通） |
| 显存 | 16.11 / 17.09 GB（94%），GPU 34–36 °C，利用率 3% |
| 系统内存 | 62 GiB 总，已用 35 GiB，可用 26 GiB；swap 未动 |
| 近期实测 | 短请求 29.6 tok/s（生成 10 token，draft 4/5 命中），expert cache 91.7%，KV 95% 命中 VRAM |
| 日志 | `/vol1/tmp/data/qwen4-iq3s.engine.log`（10 MB，持续追加） |
| 配置 | `/vol1/tmp/data/qwen4-iq3s.json`（运行中，**含 api_key 字段，勿外传**） |
| 监控页 | `http://<Tailscale-IP>:8090/`（API Monitor，需带 key 的接口另见 /api-monitor） |

## 2. 这台机器的硬件底色

- Xeon W-2223（4 核 8 线程，DDR4-2666）+ 62 GiB RAM
- AMD RX 9070 XT 16 GB（gfx1201 / RDNA4）
- 结论：16 GB 显存 + DDR4 的机器上，**Strata 的「专家常驻内存 + 选择性流式」是唯一跑得快的架构**；把整个模型丢进 GTT 的引擎（HRX-Loom 等）只有个位数 tok/s。

## 3. 从 0 到现在的时间线

| 时间 | 事件 | 关键数字 |
|---|---|---|
| 11-25 | fnOS App 首次部署（引擎 0.1.62 CUDA） | 失败：不支持 Inkling-2-Mini SQ-10 .strata |
| 11-25 ~ 12-07 | 改用独立 Terminal 0.1.75.2（App 外），Qwen4-Compact 上线 :8080 | decode 72、prefill 3000 |
| 12-01 | clone 官方 Strata 仓库到 `/vol1/docker/Strata`，试 Docker 镜像路线 | — |
| 12-07 | 调优：去 MTP（+57% decode）、LimitMEMLOCK、thinking/采样 | 20 题 16/20 |
| 12-08 | Inkling-2-Mini SQ-15 实测；社区 fork 引擎（jordan01236 补丁）UD-Q4_K_XL + MTP 上线 :8090 | decode 5.2 → 62.3（12x）；fork decode 22–62、prefill 700–908 |
| 12-12 | fork A/B：spec 2 保留；trunk40 重建 + 官方引擎 0.1.76 切换 | spec2 +23%（39 → 48）；官方 51.1、prefill +9–11% |
| 12-13 ~ 14 | 官方引擎 0.1.76 → 0.1.79（走自建代理，30 秒 372 MB）；发现 LANECELL=0 | decode +17%；LANECELL=0 prefill 2x、decode +30~47% |
| 12-15 ~ 16 | LANECELL=0 + GRID_PAD=1 应用；换 Uncensored-AD-Q4_K_M，建 strata-uncensored unit（q4_lite 0.1.83 + spec 2） | 55K decode +70~90%、chat +21~23%；Q4_K_M decode 37–45 |
| 12-19 ~ 20 | IQ3_S 部署（31 GB） | 短 decode 50 / 72（+31~42%） |
| 12-23 ~ 27 | 上游观察：0.1.93 / #12010 风险；双 V100 评估（未执行）；Muse Glimmer 1.5 30B 部署（0.1.94 + DFlash drafter） | Glimmer chat 142 但 agent 63–79 输给 Qwen4；未当主力 |
| 12-20 | 256K vs 128K A/B（256K 无惩罚）；512K 试验（后回 256K） | 512K：短写 −10~15%、38K decode −22~36% |
| 12-28 | KV int8 → q4_0；LANECELL=0 持久化；清理旧 manual 进程让 systemd 接管 8090；决策 Qwen4 仍为主力 | q4_0：chat +15.5%、agent +12.6%、4K 340.4；短 decode 40.4 |
| 12-29 | HRX-Loom Docker 试错（PLE 量化类型不兼容 / 32 GB 超显存 → 4.25 tok/s）；定论：流式专家架构才对 | — |
| 12-30 | 引擎 0.1.83 → 0.1.97 → 0.1.98；Vision 开启（CPU reader，mmproj-BF16，gpu:false） | 0.1.97：短 decode 73.8（+21%）、chat 71.2（+25%）；0.1.98 修 140K 悬崖，150K decode 69–72；vision 冷 1.4s / 热 0.4s |
| 12-31 凌晨 | NemoChonk-Nano-95B 部署尝试：引擎 0.1.97 + IQ2_XXS GGUF + DMTP5 | 长上下文 48–78（他人）vs 自测 17.8–30；pack 四源全失败 → **不部署**，留盘 |
| 12-31 | 清理磁盘 97% → 85%（删 Q4_K_M 36G + Glimmer×3 41G + NemoChonk 冗余 28G + .part 12G）；重下 Compact pack | — |
| 12-31 晚 | 引擎 0.1.98 → **0.1.99**（v0.2.47，经自建代理下载 + sha256 校验；8091 同配置 A/B 后切生产） | 38K prefill 963 vs 788（**+22%**，两轮一致）；decode 持平；vision 二进制随包升级 |
| 现在 | 引擎 0.1.99 + 模型 qwen4-uncensored-ad-iq3s（262144 ctx）+ KV q4_0 + LANECELL=0 + spec 2 + vision 开 | 官方基准 chat 69.5 / agent 84.6 tok/s |

## 4. 走过的弯路（下次可直接避开）

- **引擎版本是雷区**：16 GB gfx1201 上 0.1.85 有 140K 上下文悬崖；0.1.89 RAM 档 decode −25%；0.1.93 深上下文挂起；0.1.94 缓存自动缩水；0.1.97 有 #879 非有限值。每次升级必须 A/B + 症状监控（page fault / stall / NaN），并在 8091 同配置 A/B 通过后再切生产。
- **不要用 `cdn.gh-proxy.org` 下引擎包**（损坏），改用自建代理；模型权重走 ModelScope 直连；ModelScope 没有的仓库走 hf-mirror + aria2 `-x16`（**别单线程**，单线程仅 2.7 MB/s；旧结论「hf-mirror 大文件已死」已作废，见 §6）。
- **不并行起两套 8090**：升级前先停旧 unit，失败回滚旧 unit（保留 disabled 的 official/fork 单元 + config bak）。
- **NemoChonk 官方 .strata pack 在 Linux gfx1201 上不可用**（四个源全试过，Windows-HIP-only）。
- **HRX-Loom / 整模型 GTT 引擎在这台机不可行**（DDR4-2666 + 16 GB）。
- **Docker 路线（strata-hrx）保留但不作主力**；fnOS glibc 2.36 跑不了新引擎时才需要。

## 5. 现场看到的偏差 / 风险（需要自己决定是否处理）

1. **服务名不是 `strata`**：`strata.service` 不存在；活跃单元是 `strata-uncensored.service`，其余 5 个（official / fork / qwen4 / balanced / inkling）都是 disabled 备用。
2. **开机自启**：已 `systemctl enable strata-uncensored.service`，生成符号链接到 `default.target.wants`，`is-enabled` = enabled。注意服务绑定 Tailscale IP，而 Tailscale 是 fnOS 应用（`tailscaled` 非 systemd 单元），开机时若 `tailscale0` 尚未就绪，首次 bind 会失败，靠 unit 里的 `Restart=always` / `RestartSec=5` 自动重试；其余 5 个备用单元仍为 disabled。
3. **控制层版本滞后**：引擎已经是 0.1.99，但 unit 的 WorkingDirectory 仍指向旧终端目录 `terminal/0.1.75.2`（BUNDLE.json version=0.1.75.2）；`terminal/0.1.99` 已装好且 `current -> 0.1.99`。即 systemd 启动的 control `server.py` 是旧版，升级终端不会自动生效。另外 config 里 `cwd` 写的是 `components/control/0.1.77`，与 unit 的 WorkingDirectory 不一致。
4. **只听 Tailscale 地址**：`--host <Tailscale-IP>`，局域网 `<LAN-IP>:8090` 连不上；需要局域网访问要重启到 `0.0.0.0`（注意安全）。
5. **API key 在进程命令行里**（unit 用 `$(cat ~/.strata.key)` 展开进 argv），`ps` / `systemctl status` / journal 可见（本报告不展示具体值）。建议改用 `EnvironmentFile=`。
6. **显存占用 94%** 是设计使然（kv-resident 32768 + resident-budget 39.5 GiB），但余量小；大批量并发 / 长上下文时留意。

## 6. 下载通道（2026-12-31 晚在 NAS 上实测）

> 测试对象：`unsloth/Qwen4-35B-A3B-GGUF` 的 UD-IQ3_S 分片（32 MB range，除非另注）。所有速度写清并发数，单流与并发的差距比两家源之间的差距大（社区同结论）。

### 6.1 实测排名

| 通道 | 单线程 curl | aria2 多线程 | 结论 |
|---|---:|---:|---|
| **ModelScope 直连** | 40.6 MB/s | x8 68 / x16 68 MiB/s（17 GiB 约 4 分钟） | ✅ 首选；不耗代理流量；`unsloth` 仓库 sha256 与 HF 一致（UD3.5 已同步） |
| **hf-mirror.com 直连** | 2.7 MB/s | x8 11–13 / x16 24 / 两分片 x16 -j2 合计 ~30 MiB/s | ✅ 次选：SC117、AtomicChat 等 ModelScope 没有的仓库只能走它，必须多线程 |
| huggingface.co 直连 | rc=7 不通 | — | ❌ 不可用 |
| 自建代理（HY2）→ HF / OVH / CF | 0.24–0.36 MB/s（延迟 640 ms，前一天 320 ms） | — | ❌ 当晚退化，只配下引擎包这类 400 MB 小文件；模型走它 17 GB ≈ 20 小时且啃代理月配额，别用 |
| www.modelscope.ai | 可达（302） | 未压测 | 备用域名（Strata 内置第三源） |
| OpenI 智源 | 该仓库 404 | — | 不可用 |

### 6.2 规则

1. **先判通不通、再谈快不快**：`curl -sL -r 0-1048575 -o /dev/null -w "%{http_code} %{size_download}\n" URL` → 000 / 0 字节是通道不通（改 DNS / 并发无用），206 才是带宽 / 并发问题。
2. **权重优先 ModelScope + aria2**；社区去审查版 / Strata 包先查 ModelScope 有没有（API `/api/v1/models/<repo>/repo/files` 返回 record not found 就是没有），没有再走 hf-mirror + aria2。
3. **aria2 参数固定**：`-x16 -s16 -k1M --file-allocation=none -c --disk-cache=64M`。`-k` 默认 20M 是最隐蔽的减速项（aria2 官方实测 50 MB 文件 `-k1M` 比 `-k20M` 快 5.4 倍）；标准 aria2 `-x` 上限 16，再高无益；多文件 `-j2~4` 可再抬一点（实测两分片 x16 -j2 ≈ 30 MiB/s vs 单文件 x16 24 MiB/s）；ModelScope 上 x8 与 x16 都是 68 MiB/s，已在链路上限附近。
4. **不要预分配**：一律 `--file-allocation=none`（之前 Compact pack「假完成」的坑）；HDD / 网络盘上 `prealloc` 还会先把几十 GB 写一遍，`falloc` 也请避开。
5. **完整性**：分片名不能改、必须同目录；下完逐个 `sha256sum` 对照 HF API 的 `lfs.oid` 或仓库里的 `SHA256SUMS.txt`（下 ~30 GB 整包 + 20 GB 级 prepared 副本前先看磁盘余额）。
6. **自建代理只给小文件**（引擎包、terminal 包），月度配额有限，下模型别走它。

### 6.3 命令模板

```bash
# 官方 UD3.5 GGUF（ModelScope，约 4 分钟 / 17 GiB）
aria2c -x16 -s16 -k1M --file-allocation=none --disk-cache=64M -c -d /vol1/AI/dl \
  -Z "https://modelscope.cn/models/unsloth/Qwen4-35B-A3B-GGUF/resolve/master/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf" \
     "https://modelscope.cn/models/unsloth/Qwen4-35B-A3B-GGUF/resolve/master/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00002-of-00002.gguf"

# 去审查版 / Strata 包（hf-mirror，约 12–25 分钟 / 20 GiB）
aria2c -x16 -s16 -k1M --file-allocation=none --disk-cache=64M -c -d /vol1/AI/dl \
  "https://hf-mirror.com/SC117/Qwen4-35B-A3B-abliterated-Strata/resolve/main/<文件名>"
```

（也可用 `modelscope` CLI：支持 `--local_dir` 与断点续传。）

### 6.4 Strata 自带换源（0.1.99 终端层已支持，不必手拼 URL）

- `~/.local/share/strata/terminal/0.1.99/tools/download_source.py`：可选 `auto | huggingface | modelscope | hf-mirror`（别名 ms / hf / hf_mirror），存在 `~/.config/strata/download-source.json`。本机现值 `{"download_source": "modelscope"}`。
- 优先级：本次 `--source` / `STRATA_SOURCE` > 保存值 > `auto`。`auto` 会同时对 HF 和 ModelScope 各测 4 连接×8 MB range（5 秒封顶），ModelScope 快 1.5 倍才胜出；下载中首源掉到次源 0.3 倍（且 > 1 MiB/s）会中途切换。官方文档称 0.2.28 起支持 ModelScope、0.2.29 起 GUI 可切。
- 改法：`~/.local/share/strata/terminal/current/bin/strata setup --set-source modelscope`；单任务 `strata downloads source <id> modelscope|auto|huggingface`。
- **只管官方 pin 过 SHA-256 的文件**：`data/qwen4-sources.json` 里是 Qwen4-35B-A3B 的 Compact/Balanced/Ultra `.strata`、PLE 表、MTP/Vision/Loop、tokenizer（HF + modelscope.ai + modelscope.cn 三源字节一致）。**SC117 / AtomicChat 去审查版不在表里**，Strata 不会替你去 ModelScope 拉，仍走 §6.3 手动下载 + 本地导入。
- 引擎 / 控制层更新也有源开关：`strata update --mirror URL`、`STRATA_UPDATE_MIRROR`、`STRATA_UPDATE_SOURCE=auto|official|mirror|custom`、`STRATA_UPDATE_FEED`（不设则读 download-source.json 的 `update_*` 字段）。
- ⚠️ **给 Strata 下东西时不要挂本地 HTTP 代理**：Strata 网络层按代理地址复用同一条 CONNECT 隧道，HF 302 到 Xet CDN 后请求被塞回 huggingface.co 隧道，签名 query 被 301 丢掉 → `403 needs access` 或 ModelScope 404（上游 issue #11589，desktop 0.2.42 / control 0.1.94）。要快就用 `download-source` 选 modelscope，别 export `HTTPS_PROXY`。

### 6.5 社区其他加速法评估（2026-12）

| 方法 | 评估 |
|---|---|
| `hfd.sh` + aria2c（`-x4 -j2` 起步） | 本质是 curl+aria2 包装，优点是能按仓库批量、只重抓缺失 / 大小不对的文件；本机没装 `hf` CLI（hfd 需 curl 下脚本并先读一遍），直接 aria2c 打直链更可控 |
| `hf download` + `HF_ENDPOINT=hf-mirror` + `HF_HUB_DISABLE_XET=1` | 新版 hf CLI 默认走 Xet；Xet 对机械盘是碎片并发写（要 `HF_XET_RECONSTRUCT_WRITE_SEQUENTIALLY=1` 或 DISABLE_XET），且有已知 bug：Xet 未下完也可能返回 0 留 `.incomplete`。无必要不装 |
| `hf_transfer` / `HF_HUB_ENABLE_HF_TRANSFER` | 官方已弃用，由 hf-xet 接管，别用 |
| 多线程打 `huggingface.co` 直连 | Xet 签名 URL 绑定字节范围，aria2 多 range 会 403（社区多处实测）；本机 HF 直连本来就不通 |
| Cloudflare R2 / S3 缓存层 | 不是加速按钮，是「下好校验后再放自己对象存储」；单机无收益 |
| 迅雷 / 115 / 夸克离线 | 对 HF 新 GGUF 无缓存、无法秒传；只适合「下完后分发」，不做主通道 |
| fnOS 自带 aria2 插件 / AriaNg | 能用，但改 `aria2.conf` 重启可能回滚、RPC 方式下 `file-allocation=none` 不生效（aria2 #1851）；要 WebUI 用社区 fpk 或 `p3terx/aria2-pro`；命令行 aria2c 最省心 |
| OpenI 智源 | 本仓库 404，不可用 |

### 6.6 参考

- Strata 下载源说明：https://strata.org.cn/download-source.html
- 本机实现：`terminal/0.1.99/tools/download_source.py`、`data/qwen4-sources.json`、`strata downloads/update/setup --help`
- hf-mirror / ModelScope 实测：https://fluxbbs.com/hf-mirror-modelscope-model-download-guide
- aria2 官方调参实测：https://aria2.org/guides/speed-optimization
- HF 论坛 Xet 续传：https://discuss.huggingface.co/t/download-resume-possibility/180468
- Strata 代理 403：#11589（desktop 0.2.42 / control 0.1.94）

## 7. 引擎调优 A/B 实验（2027-01-01 凌晨，NAS 实机）

> 目的：按社区方向逐项单变量测 `--spec`、`--prefill`、`--kv-grow`、`--expert-cache-cpu-order`、`STRATA_SPEC_COST`、`STRATA_ARENA_PIN_GIB`、`STRATA_PREFILL_CPU_SHARE`。
> 方法：停生产 `strata-uncensored` → 每组在 :8091 以**生产配置副本**（vision 关、`--expert-profile` / `-save` 改指 `profile.bin` 副本，不碰生产 profile）单独起控制层 + 引擎 → 跑 bench → 杀进程 → 下一组 → 结束自动恢复生产。
> bench 定义：2 个 warmup + 5 个短写请求（max 900）+ 2 个 38K-token prefill 题（400 词随机文本 + 暗号，max 512）+ 3 个带 4 个工具定义的 agent 题（max 384）；tok/s 取自客户端流式计时，改配置 = 重启引擎（约 2.1 分钟加载）。

### 7.1 关键方法论发现：单次运行噪声 ±15–20%

同一份配置（spec 2）在不同会话里：短 decode 中位 **60.2–77.6** tok/s、38K prefill **786–967**、38K 后 decode **18–39**、agent **35–91**。最硬的证据：`kvgrow` 组实际是空操作（引擎日志 `--kv-grow is off (--kv-resident is active)`，因生产已用 `--kv-resident 32768`），它却测出短 decode 75.0、38K 后 decode 47.2——与 spec4 的「优势」同量级。**结论：单次 2.5 分钟 bench 无法分辨 < 15% 的差异；以后任何开关必须用同轮交替配对（ABBA…）+ ≥ 3 轮，且用请求级日志（drafts accepted、缓存命中率）辅助判断。** 另：控制层的对话缓存会把 38K 题后的 agent 题当「侧请求」就地处理，agent 数字天生偏噪。

### 7.2 第一轮单变量扫描（11 组，按时间顺序）

| 组 | 短 decode 中位 | 38K prefill | 38K 后 decode 中位 | agent 中位 | 备注 |
|---|---:|---:|---:|---:|---|
| base（spec 2，开工前生产配置） | 63.3 | 964 | 25.8 | 71.9 | 首个会话 |
| spec4 | 78.9 | 964 | 33.8 | 64.8 | |
| spec3 | 73.1 | 965 | 30.5 | 58.2 | |
| prefill 8192 | 65.1 | **701** | 26.8 | 42.5 | ❌ prefill −27% |
| prefill 16384 | 68.8 | **867** | 37.3 | 55.9 | ❌ 不如 auto |
| kv-grow | 75.0 | 967 | 47.2 | 67.3 | ⚠️ 空操作（被 kv-resident 覆盖） |
| expert-cache-cpu-order | 74.4 | 845 | 38.5 | 68.2 | prefill 偏低 |
| STRATA_SPEC_COST=0 | 76.4 | 967 | 27.9 | 63.3 | |
| STRATA_ARENA_PIN_GIB=13 | 71.4 | 961 | 34.1 | 65.4 | |
| STRATA_PREFILL_CPU_SHARE=0 | 74.0 | 964 | 34.1 | 76.1 | |
| base2（收尾复测 spec 2） | 60.2 | 861 | 28.9 | 50.1 | 同一配置又回到低位 |

所有组 `engine_errors` 为空（无 illegal memory access / NaN / page fault / stall）。`--prefill 8192/16384` 的 prefill 退化两轮高度一致（701/698、867/861），是唯一超出噪声的确定结论——**保持 `--prefill auto`**（0.1.99 在 gfx12 上 auto 可取到 32768 块）。

### 7.3 第二轮确认：spec 2 vs spec 4（4 轮交替配对，lite bench 每会话 1 个 38K 题、同轮同 prompt）

| 轮（顺序） | spec2 短中位 | spec4 短中位 | Δ(spec4−spec2) | spec2 38K 后 | spec4 38K 后 | 38K prefill |
|---|---:|---:|---:|---:|---:|---|
| r1（2→4） | 74.9 | 73.4 | −1.5 | 32.3 | 26.0 | 963.1 / 964.0 |
| r2（4→2） | 77.6 | 77.1 | −0.5 | 38.8 | 26.4 | 964.2 / 965.1 |
| r3（2→4） | 77.0 | 74.4 | −2.6 | 35.4 | 33.8 | 962.9 / 961.9 |
| r4（4→2） | 77.5 | 74.3 | −3.2 | 27.5 | 28.6 | 961.4 / 962.3 |
| **均值** | **76.8** | **74.8** | **−1.95（约 −2.5%，4/4 轮均为负）** | **33.5** | **28.7** | 963 持平 |

结论：**spec 4 在 0.1.99 + 本机 16 GB gfx1201 + IQ3_XXS + kv-resident 下没有收益，4 轮一致略慢约 2.5%**；短输出更少，38K 后 decode 也不占优。社区 0.1.84 的「spec4 +16%」不可外推到当前版本 / 配置。**生产保持 `--spec 2`。**

### 7.4 最终决定与状态

- **生产配置未做任何改动**：`args` / `env` 与实验前快照逐项相等（`--spec 2`、`--prefill auto`、无 `--kv-grow`、无新环境变量），vision 仍开，profile 仍指生产文件（实验用副本，未被测试覆盖）。
- 生产服务实验结束后自动恢复：`strata-uncensored.service` active、8090 `/health` `status ok / loaded true / images true`、新引擎进程已起。
- 关闭项：`--prefill 8192/16384`（实测退化）、`--kv-grow`（与 `--kv-resident` 冲突被忽略）、`--expert-cache-cpu-order`（prefill 845 偏低）、`STRATA_SPEC_COST=0` / `ARENA_PIN_GIB=13` / `PREFILL_CPU_SHARE=0`（均在噪声内、无机制支撑）、`--spec 3/4`（配对复测略慢）。
- 仍然值得做的只剩「非单变量开关」的杠杆：换 UD3.5 权重（少 10–20% 思考 token，属换模型不是调参）或 DFlash2 drafter（9070 XT 上略输 MTP，且需下载 + 打包 + 长测）；引擎参数层面这台机已到当前版本平台的局部最优。

---

## 8. 给同样在折腾的你：8 条可复用经验

1. **先定架构再调参**：显存不够时，换「专家常驻 + 流式」的引擎比任何 flag 都管用（12-08 的 fork 引擎让 decode 从 5.2 到 62.3）。
2. **升级必 A/B**：8091 同配置并行验证，通过才切 8090，旧 unit 保持 disabled 备回滚。
3. **看引擎日志，不只看体感**：日志里的 `drafts accepted`、`expert cache hit rate`、`prompt tokens ... read` 能区分「真优化」和「噪声」。
4. **单次基准会骗人**：同一配置 ±15–20% 波动，配对实验 ≥ 3 轮再下结论。
5. **下载链路三件事**：先测通不通（HTTP 206），再选镜像，最后才是并发；aria2 固定 `-x16 -s16 -k1M --file-allocation=none`。
6. **别预分配、别单线程、别用代理下大模型**；下完一定校验 SHA-256。
7. **磁盘是隐形瓶颈**：97% 时清掉旧权重才腾出空间；下 30 GB 整包前先算 prepared 副本的余额。
8. **记录比记忆可靠**：时间线、每条结论的数字和配置快照都留档，回滚时救命。

## 9. 许可与致谢

- 本文以 CC BY 4.0 分享，转载请注明出处与链接。
- 感谢 Strata 引擎作者与社区、Unsloth（UD 量化）、ModelScope / hf-mirror 提供的下载通道，以及所有在 GitHub / Hugging Face 讨论区公开实测数据的人。
- 文中涉及的第三方名称、模型与工具版权归其各自作者所有。
