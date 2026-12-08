# 2080Ti sm75 生产基线（2026-12-08）

本文件是 **2×RTX 2080 Ti NVLink** 上 Strata q4_lite 引擎的权威基线记录。
任何升级/回退/排障都以本文为准；每次变更在文末「变更日志」追加一条。

> 分支：`upgrade-v029-nvlink`　HEAD：`1d88451d6`（merge `a0cb4c00f`，上游 `v0.2.29`）
> 生产二进制：`~/projects/active/strata-2x2080ti-nvlink/build-q4lite/strata`
> 可重建源码：`~/projects/active/strata-v029-sm75`（本文件随该分支提交）

> **当前生产状态（2026-12-08 17:52 起）**：上游 **v0.2.29**（engine 0.1.77）+ 本地 sm75/NVLink
> 补丁已上线，草稿仍为 **MTP**（旧 `qwen4-rt` runtime）。升级细节与 A/B 见 §19。

---

## 一、硬件与模型

| 项 | 值 |
|---|---|
| GPU | 2 × RTX 2080 Ti（sm_75 / Turing），NVLink 桥接 |
| 引擎几何 | `q4_lite`，CUDA 13.0，`75-real` 单架构 |
| 模型 | Qwen4-35B-A3B-abliterated，Unsloth `UD-Q4_K_XL`（40 层 trunk） |
| 上下文 | `--max-context 131072`，`--kv int8`，`--kv-resident 65536` |
| MTP | `--mtp qwen4-rt`，`--batch-mtp`，`--spec 2`，`--lookup-max-t 8` |
| 双卡 | `--split-device 1`，`--layer-split 24`（运行时自动），`--pipeline-windows 2` |
| 服务 | `strata.service`（systemd user），端口 8000，`Restart=always` |

关键路径：
- 引擎二进制：`~/projects/active/strata-2x2080ti-nvlink/build-q4lite/strata`
- 运行配置：`~/.local/share/strata/install/strata-qwen4-abliterated-4x256k.json`
- 启动脚本：`~/.local/share/strata/start-qwen4-1m.sh`
- 环境变量：`~/.local/share/strata/env.extra`
- 服务 drop-in：`~/.config/systemd/user/strata.service.d/20-qwen4.conf`

---

## 二、分支拓扑

```
merged-1205-sm75 (05370699c)  ← 生产
├── 627ba26f6  merge: 上游 12-05 main (209be8e61)
│   └── 14 个本地提交（见下）
└── DFlash2 四连: 4d9c17039 → 94815cb48 → 05370699c
                                (ccf2c5515 为 DFlash2 port 起点)
```

参考分支：
- `perf/stage-copy-parallel-4002` @ `627ba26f6` — 合并上游前的本地最优基线（**不含上游 12-05**）
- `align-official-20261207` @ `26fbc96cd` — 仅上游对齐，**缺本地 perf 移植，不要用**
- `pr-8211` — 社区整合包（未合入），仅供 cherry-pick 取用

---

## 三、14 个本地提交明细

按首次提交时间排序（非拓扑序）：

| 提交 | 日期 | 作用 | 来源 PR |
|---|---|---|---|
| `3618857ba` | 11-28 | x1 第二卡专家拷贝经 GPU0 中转 | 本地 |
| `cdcf11d8b` | 12-05 | sm_80+/256-expert MoE batch 移植到 sm75 | #7996 |
| `f6ac4f175` | 11-24 | `STRATA_GDN_TC=2` sm75 张量核 GDN scan | #4876 |
| `947e26a89` | 12-05 | q4_lite 子 warp 专家内核（XB=64） | #7993 |
| `66fe4ccd8` | 12-05 | Q5_K/Q6_K down 融合内核 + sm75 WW=2 | #7987 |
| `21900a33e` | 12-05 | FP16 down 输出 `STRATA_PF_DM16=1` | #7992 |
| `708e5779c` | 12-05 | sm75 kqd16（WW=2 DM16）Q5_K/Q6_K | 本地 |
| `1b8c4f25c` | 12-05 | `t75_pair_ok` 放行 Q5_K/Q6_K down | 本地修正 |
| `ad6f8d1a4` | 12-06 | 分阶段 KV 缓存捕获 `STRATA_STAGE_COPY_PARALLEL` | #4002 |
| `627ba26f6` | 12-08 | **合并上游 12-05**（Control 0.1.75.2 / engine 0.1.75.1） | merge |
| `ccf2c5515` | 12-05 | DFlash2 Qwen4-35B-A3B 支持 | #7927 |
| `4d9c17039` | 12-06 | DFlash2 sm75 FP16 TC attention（m16n8k8 两步） | 本地 |
| `94815cb48` | 12-06 | revert：FP16 MMA 破坏接受率（63%→30%） | 本地 |
| `05370699c` | 12-06 | DFlash2 sm75 FP16 m16n8k8（draft 2.85→2.67ms，+0.7%） | 本地 |
| `ff5e7e393` | 12-08 | DFlash2 deferred tap span 清理（多轮/缓存状态污染修复） | #7929 |
| `a33cf2e0c` | 12-08 | DFlash2 `--lookup-max-t` 12/16 宽验证（**本机 VRAM 不足，见 §8**） | #7999 |
| `f7808989a` | 12-08 | DFlash2 `--prefill-head-alias`（新选项，不用则无影响） | #8480 |

> `4d9c17039 → 94815cb48 → 05370699c` 是「做-回退-重做」链，**必须按序三连 cherry-pick**。

---

## 四、与上游的关系（2026-12-08 核查）

- 上游 `Niko1221/Strata` `origin/main` = **`209be8e61`（12-05 22:12）**，**零新增提交**。
- 我们的 merge 第二父即该提交，**上游层面已是最新**。
- 8 个移植来源 PR **全部未合入 main**，必须长期保留本地分支：

| PR | 状态 |
|---|---|
| #7996 / #7987 | closed，未合入 |
| #7992 / #7993 / #4002 / #7927 / #6131 / #6001 | open |

---

## 五、构建

```bash
cd ~/projects/active/strata-2x2080ti-nvlink
# 首次或换分支后
cmake -S engine -B build-q4lite \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75-real \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda-13.0/bin/nvcc \
  -DSTRATA_ENABLE_CUDA=ON -DSTRATA_ENABLE_HIP=OFF -DSTRATA_ENABLE_SYCL=OFF \
  -DSTRATA_GEOMETRY=q4_lite -DSTRATA_NATIVE_EXPERTS=ON \
  -DSTRATA_Q6K_EXPERTS=ON -DSTRATA_OWN_CPU_QUANT=ON
# 日常重建
cmake --build build-q4lite -j 20
```

产物 ~57 MB（`57176184` B）。已在 `merged-1205-sm75` 上验证增量重建通过。

---

## 六、运行时配置

### 6.1 引擎启动参数（config 中的 `args`，摘关键）

```
--pack ~/strata-models/packs/qwen4-35b-a3b-abliterated-ud-q4_k_xl
--mmap-experts --native …/trunk40-ud-q4_k_xl.gguf
--native-dense-gguf …/trunk40-ud-q4_k_xl.gguf
--ple-gguf …/UD-Q4_K_XL/…-00002-of-00002.gguf
--expert-profile …/data/expert-profile-40x256.bin
--expert-cache auto --split-device 1 --trim-stage-weights
--spec-min-p 0.6 --mtp ~/strata-models/mtp/qwen4-rt --batch-mtp
--spec 2 --lookup-max-t 8
--max-context 131072 --kv int8 --kv-resident 65536
--pool-workers 15 --vram-reserve-mib 300
--prefill 12288 --batch-groups 2 --pipeline-windows 2
--adapt-async 1 --adapt-min-gain 5.0 --aux-cpus auto
--conversation-cache-mib 12288 --conversation-cache-slots 16
--conversation-cache-min-free-mib 2048 --conversation-cache-min-tokens 2000
--conversation-cache-park-gain 4096 --conversation-cache-rewind-keep 4096
--prompt-cache 6 --prompt-cache-spread --coupled-draft
```

> `--vision --layer-split 24 --batch 4 --expert-profile-save *` 由 `serve/server.py`
> 与 profile 在启动时按配置自动补入，不写死在 config。

### 6.2 环境变量（`env.extra` 生效项）

```
GGML_CUDA_P2P=1              STRATA_SPLIT_OWN_BUFFERS=1   STRATA_SM75_PERF=1
STRATA_X1_BYPASS=1           STRATA_NVLINK_STAGE=1        STRATA_EXPDEC=1
STRATA_GRAPH_PRIO=1          STRATA_EXPDEC_MINB=4         STRATA_SELECT_SIMT=1
STRATA_QSA_ROWS=1            STRATA_BF16_TC=1             STRATA_EXP_MODE=8
STRATA_SM70_TABLE=1          STRATA_IO_PF_GATE=1          STRATA_COLD_OVERLAP=4
STRATA_SPLIT_MTP_BATCH=1     STRATA_P2P_HANDOFF=1         STRATA_MMQ_TIER_SORT=1
STRATA_MTP_CACHE_ROOM=1      STRATA_PIPED_MTP=1           STRATA_BATCH_SELF_COMMIT=0
STRATA_SPLIT_SMALL_OWN=512   STRATA_PREFILL_AUTO_MAX=16384
STRATA_HC_Q8=0               STRATA_PIPELINE_HIT_MIN=0.15 STRATA_PREFIX_AUTO=256
STRATA_PIPELINE_LAZY_CHAIN=1 STRATA_PIPELINE_SWITCH=…/switch/pl.switch
STRATA_PIPELINE_LOOKUP_RUN=1
STRATA_PF_W16_CACHE_MIB=6144 STRATA_PF_FUSED_SM75=1      STRATA_PF_FUSED_KQ=1
STRATA_PF_DM16=1
（另有 STRATA_SPLIT_TIMING / DRAFT_TIMING / DECODE_TIMING / PIPELINE_DEBUG 诊断项常开）
```

---

## 七、性能基线（2026-12-08 实测）

### 7.1 各构建对比

固定 prompt、串行单请求、请求间冷却 18s，2 次取中位：

| 构建 | 2K decode | 32K prefill | 96K prefill | 96K decode |
|---|---|---|---|---|
| 升级前生产（`strata.bin.before-7382-20261206-204346`） | 111.1 | 4409 | 4845 | 43.4 |
| `perf/stage-copy-parallel-4002`（合并前基线） | 112.2 | 4424 | 4839 | 48.1 |
| `align-official` + 5 提交（错误路线） | 109.9 | 3402 | 3787 | 24.2 |
| **`merged-1205-sm75`（现生产）** | **113.4** | **4403** | **4825–4898** | **86.1（中位）** |
| `merged-1205-sm75` + DFlash2 三提交（pick 版） | 125.3–110.9 | 4393–4399 | 4797–4836 | 69.2–70.4 |

> 注：pick 版与基线在噪声范围内持平（decode 单次波动 ±10%），未引入退化。

### 7.2 口径说明

- **96K decode 抖动大**（64.5 / 86.1 / 94.9 三连测），受专家缓存出槽与内存压力影响，
  **单次结果不可作为结论**；prefill 稳定（±2%）。
- **decode 160+** 是编程任务口径（格式重复率高、MTP 接受率高），通用文本约 113；
  两者不可直接比较。
- **prefill 5000+** 本轮未复现，本机此配置实测最优 ~4898（96K）。该数字的原始条件待确认。

### 7.4 草稿模型与接受率（`/metrics` 实测）

**当前启用的是 MTP，不是 DFlash2**。日志明确指出：
`Drafting: MTP (DFlash2 is for Qwen3.8-Flash-Next only)`。

| 项 | 值 |
|---|---|
| 草稿模型 | `~/strata-models/mtp/qwen4-rt/`，Qwen4 单层 MTP 头，`dense.txt` 显示 Q8_0 2048×2048 + Q8_0 专家（256 experts / n_embd 2048 / n_ff 512），1.9 GiB（dense 1.1G + experts 816M） |
| DFlash2 pack | `~/strata-models/dflash2/qwen4-dflash2-q8_0.pack`（515 MB，12-06）**存在但未启用** |
| 投机参数 | `--spec 2`（每轮 2 步）、`--spec-min-p 0.6`、`--lookup-max-t 8`、`--coupled-draft`；engine 报告 `spec=8 / mtp_max=2 / lookup=3` |
| 接受率（全局累计） | 218 / 271 = **80.4%** |
| 接受率（代码任务，256 token） | 121 / 137 = **88.3%**，decode **132.4 tok/s** |
| 接受率（通用短文本 128 token） | 约 70–79% |
| 接受率（96K prompt，仅 4 token） | 1/2（样本太小，无统计意义） |

> 代码任务接受率明显高于通用文本，这就是「decode 160+」口径的来源方向。

### 7.4.1 DFlash2 启用 A/B（临时 config，未经生产部署）

用 `split_engine_note` 绕过 `drafting.apply` 的 Flash-Next 门控，临时以
`--draft dflash2 --draft-model qwen4-dflash2-q8_0.pack --draft-tap block-input
--draft-fallback none --spec 6 --draft-conf 0.35` 启动（`/metrics` 确认 `drafting: dflash2`）：

| 场景 | MTP（基线） | DFlash2 | 结论 |
|---|---|---|---|
| **代码任务 256 token** | 132.4 tok/s，接受率 88.3%（121/137） | **199.9–204.7 tok/s**，接受率 80.5–81.1%（202–249 offered） | **+51%**，输出与 MTP **逐字一致**（1161 字符全同） |
| 通用短文本 128 token | 110.9 tok/s，接受率 70–79% | 103.6–114.4 tok/s，接受率 42.7–59.4% | 基本持平 |
| 96K 长 prompt | 24 tok/s，`offered=2` | 15.3 tok/s，`offered=0` | **退化**：drafter 不工作且更慢 |
| 32K prompt | 79 tok/s，`offered=2` | 53.7 tok/s，`offered=0` | 退化 |

**结论**：DFlash2 对结构化代码任务收益极大（达到并超过 160+），但对长上下文退化且
`offered=0`。**不宜全局启用**；正确做法是 `--draft auto`（双 drafter 常驻）并在请求级
用 `draft=mtp|dflash2` 按场景选择——引擎 help 支持该模式，尚未验证。

生产已恢复为 MTP（配置未改动）；临时 config 存于
`/tmp/opencode/config-df2.json`、`/tmp/opencode/start-df2.sh`。

### 7.4.2 `--draft auto` 双 drafter 模式：**本机不可用**

`--draft auto --draft-rule learn` 想按每类请求的 tok/s 自动选 drafter，但引擎源码
（`generate.cpp:8674`）明确拒绝：

```cpp
o.draft_auto && (!split_devs.empty() || o.batch > 0)
  ? "--draft auto (both drafters) is for one card and one request at a time;
     --draft dflash2 runs on a layer split"
```

本机同时踩中两条：`--split-device 1`（双卡 layer split）+ `--batch 4`。
实测：patch `server-auto-test.py` 绕过 `drafting.apply` 后引擎确实以 `--draft auto`
启动，但 `use_df2=false`，`learn` 全程只走 MTP（offer 51/103 是 MTP 的窄窗口），
DF2 的 200 tok/s 从未出现。已删除临时补丁、恢复生产。

**结论**：本机双卡配置下 `--draft auto` 无法启用 DFlash2，请求级 `draft=df2` 也无效。
若要用 DF2 的 200 tok/s，只能**全局** `--draft dflash2`（付出长上下文退化），
或另起一个禁用 `--pipeline-windows`/`--batch` 的单卡实例。

### 7.4.3 全局 DF2 过夜试验（2026-12-08 02:14 → 09:12）：**失败，已回退**

跑了约 7 小时、`totals` 记录 1489 请求 / 108 万输出 token。结果：

- 全局接受率 59.5%（34 万 offered / 20 万 accepted），但**这是早期请求拉高的**。
- **试验末尾最近 12 个请求全部 `offered=0`**：drafter 在并发任务下完全停摆。
- 并发日志（多个 slot 同时 `answering`）速率只有 25–60 tok/s，与 MTP 并发无差别，
  完全没有单请求时的 200 tok/s。

**根因（源码 `generate.cpp:8196-8246`）**：

```
--draft dflash2 在 --batch 下用「每 slot 一个 drafter」（STRATA_BATCH_DF2）。
但本机 --batch-groups 2（双卡 layer-split 默认流水线分组）时：
  "a layer split with --batch pipelines the slots in groups by default and
   the pipelined groups run no slot drafts"
→ batch_df2_wanted=false，batch_mtp=false → 并发请求零 draft。
```

即：单请求时 DF2 solo drafter 生效（200 tok/s）；**并发时 drafter 被关掉**，
只剩无 draft 的流水线窗口。整晚的真实负载全是并发，所以 DF2 **零收益**，
且长上下文还有退化（96K 单请求从 24 → 15 tok/s）。

**最终决定**：生产回退 MTP。DF2 的双赢（单请求快 + 并发也快）在本机做不到：
- `--batch-groups 1` / `STRATA_BATCH_MTP_SERIAL=1` 可让并发走 serial 窗口带 draft，
  但失去双卡流水线并行（源码自称 4 流快 25–30%），需实测才知道净收益。
- 或另起单卡 DF2 专用实例给编程任务。

> 试验期间 config 备份在 `~/backups/strata/config.before-df2global-20261208-021416.json`，
> 已于 09:12 用其回退。

> DFlash2 若启用需绕过 `server.py` 的 Flash-Next 门控，且历史上有 FP16 MMA 破坏接受率
> （63%→30%）的坑——本地 `05370699c` 已修，启用后接受率 81% 证明修复有效。

### 7.5 chunk 实验

`--prefill 16384` vs `12288`：96K prefill 4738 vs 4734，**无差别**，保持 12288。

---

## 八、已验证的开关结论

| 开关 | 结论 |
|---|---|
| `STRATA_PF_FUSED_KQD=1` | **sm75 变慢 ~4%**（14.3K prefill 5.55→5.76s），保持默认关闭 |
| `--prefill 16384` | 无收益，保持 12288 |
| `STRATA_PF_FUSED_SM75/KQ` | 必需，Turing 走融合内核的前提 |
| `STRATA_PF_DM16` | 必需，#7992 的 FP16 down 输出 |
| `--lookup-max-t 10 / 12` | **本机启动失败**：`mtp: max_t out of range`（12 行宽验证需额外 VRAM，双卡此配置只余约 15.8 GiB）。保持 8 |
| PR #8306 zero-borrow | 需 `!multi_gpu`，`--split-device 1` 不触发，**不适用** |
| PR #8159 HC_BF16TC | 需 BF16 Tensor Core，sm75 无，**不适用** |

---

## 九、合并上游 12-05 的冲突处理（3 文件 9 处）

原则：**保留 Turing/sm75 专用路径，同时接收上游新结构**。

| 文件 | 处理 |
|---|---|
| `engine/src/kernels/cuda/iq_kernels.cu` | 保留本地超集：NT=512 子 warp、`TD==40 && n_items==16`；上游限定 `NT == 256`，此处放宽 |
| `engine/src/prefill/kernels.cu` | 保留 sm75 单缓冲 GDN TC scan（`kTcScanSmemOne`），并接收上游 4-tile split scan |
| `engine/src/prefill/moe_fused_iq.cu` | 采用上游字段名（`occ_kqd5/6`、`kqd4`），**去掉上游 `!d.t75` 门控**，保留 sm75 WW=2 Q5_K/Q6_K down 与 #7992 DM16（`kqd16`） |

---

## 十、回退

### 10.1 二进制回退（最快）

```bash
systemctl --user stop strata
cp ~/backups/strata/strata.before-merged-20261208-003034 \
   ~/projects/active/strata-2x2080ti-nvlink/build-q4lite/strata
systemctl --user start strata
```

其他历史二进制：`~/backups/strata/strata.bin.before-*`、`~/backups/strata/strata-q4lite-pre-*/`

### 10.3 草稿模式回退（DF2 ↔ MTP，只改 config，不动二进制）

生产 config：`~/.local/share/strata/install/strata-qwen4-abliterated-4x256k.json`

```bash
# 从全局 DF2 回退到 MTP（推荐过夜试验后恢复）
cp ~/backups/strata/config.before-df2global-20261208-021416.json \
   ~/.local/share/strata/install/strata-qwen4-abliterated-4x256k.json
systemctl --user restart strata
# 验证: /metrics 的 engine.drafting 应为 "mtp"
```

反向切到 DF2：备份现有 config → 删除 `args` 中的 `--batch-mtp`/`--coupled-draft`
→ 追加 `--draft dflash2 --draft-model ~/strata-models/dflash2/qwen4-dflash2-q8_0.pack
--draft-tap block-input --draft-fallback none --spec 6 --draft-conf 0.35 --spec-min-p 0.6`
→ 顶层加 `"split_engine_note": "DFlash2 global"`（绕过 `drafting.apply` 的 Flash-Next 门控）
→ `systemctl --user restart strata`。

> 关键：**必须加 `split_engine_note`**，否则 server.py 会把 `--draft dflash2` 剥掉并回退 MTP。

### 10.2 源码回退

```bash
git switch perf/stage-copy-parallel-4002   # 本地最优基线（不含上游 12-05）
git switch align-official-20261207         # 仅上游对齐
git switch merged-1205-sm75                # 返回生产
```

---

## 十一、后续待办

### 11.1 精选 cherry-pick（来自社区 #8211）

**已完成（2026-12-08）**：DFlash2 三个提交已无冲突合入并验证，见 §3 与 §12。

| 提交 | 内容 | 结果 |
|---|---|---|
| `7382acda8` → `ff5e7e393` | DFlash2 deferred tap span 修复（#7929） | ✅ 合入 |
| `476a5cc69` → `a33cf2e0c` | DFlash2 `--lookup-max-t` 12/16 | ✅ 合入（本机 VRAM 不足无法启用） |
| `f4e47123d` → `f7808989a` | DFlash2 `--prefill-head-alias` | ✅ 合入 |
| `3e61baf01` | sm_75/86/89/121 多架构审计修复 | ❌ **放弃**：10 个文件冲突，改动针对 #8211 的 sm_120 新代码，本分支没有 |

### 11.2 其他

- #8341（sm_86 包）：KV_LEND、wide window 9..16，需逐个验证 sm75 适用性。
- #7709（HC_FAST，draft）：作者要 sm75 数据才继续，可回帖提供本机测数。
- 确认用户记忆的「prefill 5000+ / decode 160+」原始条件。

---

## 十二、变更日志

| 日期 | 变更 | 结果 |
|---|---|---|
| 2026-12-08 00:30 | 建立 `merged-1205-sm75`：perf 基线 + 上游 12-05 | 96K prefill 4849 |
| 2026-12-08 00:33 | 叠加 DFlash2 四提交 | 96K decode 中位 86.1，prefill 持平 |
| 2026-12-08 00:36 | 部署到生产 `strata.service` | 验证正常 |
| 2026-12-08 00:49 | 主仓库 `build-q4lite` 增量重建验证 | exit=0，产物一致 |
| 2026-12-08 | 建立本基线文档 | — |
| 2026-12-08 01:09 | cherry-pick 社区 #8211 的 3 个 DFlash2 提交 | 编译通过 |
| 2026-12-08 01:20 | A/B：pick 版 vs 基线 | 2K 125.3 / 32K 4393 / 96K 4836，持平无退化 |
| 2026-12-08 01:24 | 试 `--lookup-max-t` 12 / 10 | 均 `max_t out of range`，VRAM 不足，保持 8 |
| 2026-12-08 01:35 | fast-forward 合入 `merged-1205-sm75` 并部署 | 生产验证 110.9 / 4399 / 4797 |
| 2026-12-08 02:14 | 生产 config 切全局 `--draft dflash2`（过夜试验） | 代码任务 196.8 tok/s；2K 116.4 / 32K 62.2 / 96K 57.9 |
| 2026-12-08 09:12 | 过夜试验失败（并发下 drafter 停摆）→ 回退 MTP | 1489 请求，末尾 12 个全 `offered=0`；`drafting: mtp` 已恢复 |
---

## 十三、ds-bot part 自动切换排查（2026-12-08）

### 现象
Bot 会话 "Noted. I have my handoff note and carry on from here."（18 token）反复出现，
part 号累积到 4/17/29/82/165/201/290/318，旧 part 长到阈值就切新 part。

### 结论：不是压缩失效，也不是引擎问题
- 该句是 **ds-bot 写死的常量** `HANDOFF_ACK`（`constants.js:45`），由 `parts.js:5470`
  的 `llm/stream` 钩子在"新 part 只有裸 handoff、无真实工作"时**直接合成返回**，
  **根本没调用模型**。引擎日志里搜不到它。
- 切 part 是 ds-bot 自己的 `checkContext`（`parts.js:5228`），与压缩插件是两套机制。
- 压缩插件 `dsh-compaction-policy`（0.9/24576）在 DSH 设置文档里（不在 cordis.patch.yml），
  正常工作，但 ds-bot 的 check line 更早触发，压缩永远轮不到。
- 新 part 上下文仅 16K/131K（12%），`compactions: 0` —— 压缩没参与。

### 阈值计算（strata/qwen4, window=131072, maxTokens=32768）
- usable = 131072 − 32768 = 98304
- 原 check line = 98304 × 0.8 = **78643**（约 60% 窗口就切）
- hard line = 98304 × 0.95 = 93389
- `AUTO_SWITCH_RESUME_LIMIT=3` 只拦 midTurn（step>1/carried），idle 触发绕过。

### 已改（待重启生效）
`~/.dsh/profiles/web/cordis.patch.yml` 的 `bot` 条目加 `checkRatio: 0.88`
→ check line 78643 → **86508**，延后约 8K；hard line 不变。
- 备份：`~/backups/dsh/cordis.patch.yml.before-checkratio-20261208-095136`
- YAML 解析通过（15 条目），diff 只加 4 行
- **需重启 dsh-web 才生效**（plugin config 启动时读取）。重启中断所有会话，时机由用户定。

### 待观察
重启后看新 part 的 `contextTimeline.requests[].total` 是否爬到 ~86K 才切（而非 ~78K），
以及 part 号增长是否放缓。

---

## 十四、多并发启用 DFlash2 的源码排查与实测（2026-12-08）

### 源码里的开关（generate.cpp）
- `STRATA_BATCH_DF2=1`（forced，8203 行）：让 `batch_df2_wanted=true`，
  给每个 batch slot 一个 DF2 drafter（共享 pack，各自 23 MiB K/V ring）。
- 第二道门（8233 行）：layer-split 且 `batch_groups>1 && !mtp_piped` 时关掉 draft。
  过法：`--batch-groups 1`（serial）或 `STRATA_PIPED_MTP=1`（但那是 MTP draft，非 DF2）。
- `STRATA_BATCH_DF2_DEFER=0`（17461 行）：每轮都 draft，不等 spare row。
- `--draft auto`：源码硬拒双卡（`o.draft_auto && !split_devs.empty()`）。

### 实测（同 prompt、带短历史让 DF2 有 log、temperature=0）
| 并发 | MTP 总吞吐 | DF2 serial 总吞吐 |
|---|---|---|
| N=2 | 55.7 tok/s | 86.7 / 76.0 / 72.5（均值 ~78，**稳定赢 +40%**） |
| N=4 | 67.5 tok/s | 98.0 / 64.3 / 58.7（均值 ~74，波动大，持平） |

关键：DF2 **必须有对话历史**（`offered` 才能 >0）。无历史的冷请求 `offered=0`、
接受率为 0、速度大幅落后（这是之前误判"DF2 并发慢"的原因）。引擎日志原话：
`DFlash2: context rows not the drafter's to give ... it drafts poorly for the first rounds`。

### 结论
- **N≤2 并发**：DF2 serial 明显赢，可考虑按并发度分流。
- **N≥4 并发**：DF2 serial 波动大、均值持平 MTP，且牺牲双卡流水线并行
  （源码自称流水线 4 流快 25-30%），得不偿失。
- 引擎设计取舍：DF2 的 per-slot draft 与双卡流水线互斥，无法两全。
- 实验脚本：`/tmp/opencode/conc_bench.py`、`start-df2batch.sh`。

---

## 十五、社区并发优化排查（2026-12-08）

### 搜到的相关 PR/Issue（均未合入 main）
| PR/Issue | 内容 | 结论 |
|---|---|---|
| #4121 | `STRATA_PIPED_MTP=N` 让流水线分组带 **MTP** draft | ✅ **已在我们引擎里**，MTP 并发基线 67.5 就是它 |
| #3882 | DF2 上 serve solo stream | ❌ 明确说 batch slots 仍用 MTP，不支持并发 |
| #5726 | `--batch-mtp-multistep` 并发多步 draft | ❌ 依赖 #5662 fixed-slot 重构（1800 行），与我们的 generate.cpp 有 8 处深层冲突；且只支持单卡 `--unified-slots`，双卡 layer-split 用不上 |
| #8326 | `--kv-grow` + batch slots 共享 KV | ⚠️ 未合入，且作者实测"两流和串跑一样慢" |
| #8693 | 8GB GPU 5 项小优化（AVX2 / PLE prefetch） | ⚠️ 部分只帮 DF2 solo，不帮并发 |
| #8684 | sm_120/Blackwell 优化 | ❌ sm75 用不上 |

### 结论
**社区没有能直接提升双卡并发总吞吐的现成分支。**
- DF2 在 pipelined groups 里 draft 没人做出来；流水线里的 draft 用的是 MTP。
- 我们的 `STRATA_PIPED_MTP` 已经是社区 #4121 的成熟实现。
- #5726 依赖的重构与我们分支冲突过大，强行合入等于重写 MTP slot 路径，风险极高。

### 最终生产决策
生产回退 **MTP**（`drafting: mtp`，`batch_slots: 4`），
理由：真实负载下 DF2 多数请求 `offered=0`（需对话日志，跨 part/缓存淘汰会丢），
而 serial 牺牲双卡流水线并行；社区也证明流水线 4 流比 serial 快 25-42%。

---

## 十六、单流 1M + DF2 试验配置（2026-12-08 11:23 起，跑一天验证）

### 与前一次 DF2 试验的区别
#14/#15 的 DF2 是 `--batch 4` serial（并发），本配置是**真单流**：
- config 顶层 `parallel: 1`（关键！server.py 据此注入 --batch，不设就是 4）
- args 里删掉 `--batch`/`--batch-groups`/`--batch-mtp`/`--pipeline-windows`/`--coupled-draft`

### 关键参数
| 项 | 值 | 说明 |
|---|---|---|
| model_name | `qwen4-35b-a3b-abliterated-1m` | 与 128K 区分 |
| `--max-context` | 1048576（1M） | 模型训练上下文仅 262144，引擎警告位置外推风险 |
| `--kv int8` + `--kv-resident 262144` | 256K 驻留 VRAM，其余流式 | 6.19 GiB pinned RAM |
| `--spec 6` + `--draft dflash2` + block-input + fallback none | DF2 solo | 窗口 8 |
| `--mtp` + identity vocab | DF2 需要它的 vocab 文件 | |
| `--prefill 16384`, `--conversation-cache-mib 8192`, slots 4 | 单流资源 | |

### 实测
- 启动 20s 就绪，`/metrics`: `drafting: dflash2`, `batch_slots: None`（确认单流）
- 短请求（有历史）：**188.5 tok/s**，接受率 100/132=76%
- 长上下文（49.5K prompt）：引擎日志 prefill 4092 tok/s，DF2 `drafts accepted 279 of 474`（59%）
- 冷启动 16-17s（PLE/专家缓存首次加载），预热后 <1s

### 备份与回退
- 切换前 config: `~/backups/strata/config.before-1m-df2-20261208-111219.json`
- 回退：cp 该文件覆盖 config → `systemctl --user restart strata`

### 待观察（跑一天）
1. 1M 位置外推质量（引擎警告超训练上下文 262144，"can lose track"）
2. 长对话 DF2 接受率是否维持 59%+
3. pinned RAM 6.19 GiB 是否稳定，无 OOM
4. 单流 188 tok/s 是否持续（vs MTP 单流 132）

---

## 十七、最终生产配置（2026-12-08 11:30 起）

用户决策：**回退到 4 并发 MTP**。理由：真实任务以单流为主时 DF2 单流未带来净收益，
而 MTP 4 并发稳态总吞吐 67.5 tok/s 更稳（DF2 4 并发波动 59–98）。

- config: `config.before-df2global-20261208-021416.json` 覆盖回去
- `parallel: 4`、无 draft 参数、`model_name: qwen4-35b-a3b-abliterated-4x128k`
- `/metrics`: `drafting: mtp`, `spec: 8`, `batch_slots: 4` ✅
- 冒烟：正常

---

## 十九、正式升级到 v0.2.29（2026-12-08 17:52 CST 上线）

本节是 §18「评估」的落地结果：**生产已从 12-05 基线真正升级到上游 v0.2.29**，
并保留全部本地 sm75/NVLink 补丁。§18.3 的生产锁定值由本节取代。

### 19.1 源码与构建

| 项 | 值 |
|---|---|
| 升级分支 | `upgrade-v029-nvlink`（worktree `~/projects/active/strata-v029-sm75`） |
| merge 提交 | `a0cb4c00f`，第二父 `3f72fa282` = 上游 `v0.2.29` |
| 基线父提交 | `1ba518e8b`（`eval-mtp1207-official`） |
| 构建目录 | `~/projects/active/strata-v029-sm75/build-v029-sm75` |
| 产物 | `strata` 62,490,840 B，sha256 `8e2ad53d…4b8477` |
| 引擎版本 | `strata 0.1.77`（`session is up (engine 0.1.77)`） |

构建参数与 §5 完全一致（`75-real`、q4_lite、CUDA 13.0）。

### 19.2 冲突处理（12 文件 / 42 处）

原则：上游新增能力全收，本地 sm75/NVLink 语义不丢。

| 文件 | 处理 |
|---|---|
| `engine/src/kernels/cuda/iq_kernels.cu` | 保留本地超集：子 warp 行去掉上游 `NT == 256` 门控、保留 `TD==40 && n_items==16`；接收上游 `NV16_SUB8` / `HALO_SUB512`；模板参数 `XB` 改名 `NITEMS` |
| `engine/src/prefill/kernels.cu` | 保留本地 sm75 单缓冲 GDN-TC（`kTcScanSmemOne`、`ai==3`）；**删除上游只认 sm_80 的 `bin80_ok` 门控**（否则 sm75 上 TC 路径直接返回 NotSupported） |
| `engine/src/prefill/gdn_tc.cuh` | 同时保留 `kTcScanSmemOne` 与上游 `kTcScan8cSmemSplit` |
| `engine/src/kernels/cuda/qsa_prompt_attn.cu` | 先走上游 FP16 v3（sm80+、`k_pool`），再回落本地 sm75 int8 路径（`STRATA_QSA_WARP`） |
| `engine/src/prefill/moe_fused_iq.cu` | 采用上游 `iq_down_format(WT)` 超集 |
| `engine/src/kernels/cuda/dflash2.cu` | 采用上游 BF16 ring / tree / PDL 超集；保留本地 sm75 FP16 `m16n8k8` 路径（`f2bf16x2` 在 sm75 发 fp16）与 INT8 GEMM 的 `sm_80+` 门控 |
| `engine/src/core/dflash2.cpp`、两个 dflash2 头文件 | 采用上游版本（BF16 ring、`void*` ring、wide verify、tree mode） |
| `terminal/data/settings-register.json` | 采用上游元数据（line 647） |

NVLink 相关代码路径核对：`STRATA_X1_BYPASS`（`x1_bypass.hpp` + `expert_cache.cpp`）、
`STRATA_P2P_HANDOFF`（`generate.cpp`）、`STRATA_P2P_DECODE_SCATTER`（`verify.cpp`）均在。
旧 `strata-0.2.16` 的 `set_handoff_peer` / `copy_peer` 已由上游 #6023 的 P2P handoff 取代，
运行时开关仍是 `STRATA_P2P_HANDOFF=1`。

PR `#8737` **未合入**（§18.2.3 真实任务负收益）。

### 19.3 上线验证

- 17:52:52 停 `strata.service` → 换 `build-q4lite/strata` → 启动；40s 后 `/v1/models` 200。
- 18:02 用持久路径 `~/projects/active/strata-v029-sm75` 重建（同尺寸，路径嵌入导致哈希不同），
  再次切换并冒烟通过；生产二进制 sha256 `8e2ad53d…4b8477`。
- 冒烟：`temperature 0` 要求输出 `{"a":1,"b":[2,3],"c":"ok"}`，**逐字一致**；28 token / 0.49s。
- 日志：`session is up (engine 0.1.77)`，`verify: captured the 8-token window … no error`。
- **严格 A/B（同一批 prompt、同一 config、同一台机器，只换二进制）**：

串行单请求 prefill（2 次取中位，`timings.prompt_ms`）：

| 构建 | 32K（31.7K token） | 96K（97.1K token） |
|---|---:|---:|
| 旧 `merged-1205-sm75` | 4,180 tok/s | 4,745 tok/s |
| **v0.2.29 + sm75/NVLink** | **3,996 tok/s** | **4,712 tok/s** |
| 差异 | -4.4% | -0.7% |

4 并发 × 32K（`strata-bot-concurrency.py --bots 4 --prompt-tokens 32768`）：

| 构建 | 墙钟 | TTFT p50 | TTFT p95 | 显存峰值 |
|---|---:|---:|---:|---|
| 旧 `merged-1205-sm75` | 42.6s | 31.2s | 41.6s | 20.0 / 19.9 GB |
| **v0.2.29 + sm75/NVLink** | 42.0s | 30.7s | 41.0s | 20.0 / 19.9 GB |
| 差异 | -1.5% | -1.5% | -1.4% | 持平 |

结论：**v0.2.29 对 prefill 没有实质提升**，单请求 32K 约 -4%、96K 约 -1%（在 ±6% 的
run-to-run 抖动内），4 并发基本持平。升级价值在版本对齐与上游能力，不在 prefill 性能。
（§19.3 早期版本曾拿 12-03 的 `int8-b4-nopar` 52.9s 作对比，那是另一代 config/build，
 不能归因于 v0.2.29，已替换为本节严格 A/B 数据。）

- 多步 agent 链路（4 任务 × 6 步，33K 材料，任务顺序执行）：
  cold prefill 中位 7.86–7.93s、warm prefill 中位 0.95s、缓存命中 0.814，
  与 §18.2.3 旧基线（7.9s / 1.07s / 0.813）持平或略好；单步生成 110–137 tok/s。

### 19.4 回滚

完整快照：`~/backups/strata/upgrade-v029-20261208-175237/`（含旧二进制、config、env、unit）。

```bash
systemctl --user stop strata
cp ~/backups/strata/upgrade-v029-20261208-175237/strata.before-v029 \
   ~/projects/active/strata-2x2080ti-nvlink/build-q4lite/strata
systemctl --user start strata
```

源码回退：`git switch eval-mtp1207-official`（HEAD `1ba518e8b`）。

### 19.5 注意

- 生产 config 仍指向旧 MTP runtime `~/strata-models/mtp/qwen4-rt`（§18.2.4 结论：新 1207 无净收益）。
- DFlash2 的 sm75 FP16 路径保留但生产未启用（生产是 MTP）。
- **主仓库 `~/projects/active/strata-2x2080ti-nvlink` 仍停在 `eval-mtp1207-official`**；
  新代码在 worktree `~/projects/active/strata-v029-sm75` 的 `upgrade-v029-nvlink` 分支。
  后续重建请在 `~/projects/active/strata-v029-sm75/build-v029-sm75` 里做，或把主仓库切到该分支后重建，
  避免主仓库旧源码覆盖新二进制。
