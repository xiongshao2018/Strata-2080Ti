# 2x RTX 2080 Ti (sm_75) NVLink: 4x128K serving tuning

This document records the deployment and the measurements behind the tuning of the
`Strata-2080Ti` fork: Qwen4-35B-A3B (abliterated, UD-Q4_K_XL, ~5.49 bpw), two RTX 2080 Ti
22 GB over NVLink (NV2), 62 GB RAM, CUDA 13.0, `strata` v0.2.29 / engine 0.1.77.

## Production configuration

```
--pack .../qwen4-35b-a3b-abliterated-ud-q4_k_xl
--native / --native-dense-gguf / --ple-gguf   (trunk40 GGUF)
--expert-profile .../expert-profile-40x256.bin
--expert-cache auto
--split-device 1 --trim-stage-weights --layer-split 24
--mtp ~/strata-models/mtp/qwen4-rt --batch-mtp --spec 2 --spec-min-p 0.6
--lookup-max-t 8 --coupled-draft
--max-context 131072 --kv int8 --kv-resident 131072
--prefill 12288 --prefill-pipe 3072
--batch 4 --batch-groups 2
--vram-reserve-mib 700
--conversation-cache-mib 6144 --conversation-cache-slots 4
--prompt-cache 6 --prompt-cache-spread
```

No `--mmap-experts`: the experts come from the RAM arena, which the pipelined concurrent
read requires (it refuses staged/mmap sources).

`env.extra` of note:

```
STRATA_SM75_PERF=1 STRATA_X1_BYPASS=1 STRATA_NVLINK_STAGE=1 STRATA_EXPDEC=1
STRATA_GRAPH_PRIO=1 STRATA_EXPDEC_MINB=4 STRATA_SELECT_SIMT=1 STRATA_QSA_ROWS=1
STRATA_BF16_TC=1 STRATA_EXP_MODE=8 STRATA_SM70_TABLE=1
STRATA_PIPED_MTP=1 STRATA_BATCH_SELF_COMMIT=0
STRATA_PIPED_CONCURRENT=1
# STRATA_SPLIT_MTP_BATCH: off (it blocks the concurrent read)
```

The deployed binary keeps the fork's NVLink patches:
`build-q4lite/strata`, sha256 `8e2ad53d2af43bcd13788f781ac07f82e3bb0b3dc80fea454624bb09724b8477`.

## Upstream v0.2.29: no prefill gain

Same flags, same expert profile, 20K cold prompt:

| build | 32K prefill | 96K prefill |
|---|---|---|
| previous production | baseline | baseline |
| v0.2.29 | −4.4% | −0.7% |

Both inside run-to-run noise. The 0.2.29 release notes' prefill figures were measured on a
different build era; the fork's own A/B is flat (see the earlier correction commit).

## What the 4-way tuning changed

### 1. Prompt reads beside the pipelined groups (the big one)

With `--batch-groups > 1`, a prompt was read in one run and **every decoding slot stopped**
until it finished (upstream #1906). Measured: three streams decoding, then one ~52K prompt
arrives.

| | decode stall | joiner TTFT | rows decoded during the read |
|---|---|---|---|
| before | 11.07 s, 0 tokens | 10.97 s | 0 |
| `STRATA_PIPED_CONCURRENT=1` | **0.45 s** | 14.63 s | 1,288 (90.3 rows/s) |

4 x 2.2K concurrent requests, 3 rounds:

| | median tok/s | min tok/s |
|---|---|---|
| before | 34.5 / 37.4 / 36.5 | 20.3 / 24.7 / 17.6 |
| after | 48.4 / 55.6 / 53.5 | 44.7 / 52.7 / 41.4 |

Cost: with decoding in flight a long read runs 25–33% slower (solo reads are unchanged).
That is the stated trade: a stable stream instead of a fast-but-stalled one.

Enabling it required:

- `STRATA_SPLIT_MTP_BATCH` off (its batched draft K/V frees wait on the device; measured
  cost of dropping it is inside noise: median 32.9–36.2 vs 36.5–37.4, prefill +90 ms);
- `--mmap-experts` off (the concurrent read refuses a source that stages its blobs).

### 2. Prompt read in pieces (tested, not adopted)

`STRATA_PIPED_READ_PIECE=2048` + `STRATA_PIPED_DECODE_MAX_MS=300`: stall 11.07 -> 4.04 s,
but joiner TTFT 10.97 -> 18.38 s (+68%). Rejected: TTFT is the primary goal here.

### 3. Experts: 100% VRAM resident, no decode shuttling

In the arena mode every expert pair is resident (CUDA0 6144, CUDA1 4096 of 10,240).
`decode timing` shows `CPU experts 0.01–0.03 entries/window`, `PCIe 0.00`,
`0 swaps/window`, hit rate 99.9–100%. Prefill temporarily evicts ~184 experts for its
96-slot streamed ring and refills them; that is the prompt path's design.

`--pcie-frac 0.15` (deliberately shuttling more) was flat: 4,884 tok/s prefill vs 4,879,
decode unchanged, `PCIe 0.00`. More shuttling does not help when the set already fits.

### 4. VRAM reserve A/B

| `--vram-reserve-mib` | 95K prefill | 4x2.2K median | CUDA0 free |
|---|---|---|---|
| 700 | 4,856 / 4,859 tok/s | 51.5 / 52.5 / 52.7 | 4.1 GB at start, 2.5 GB after refill |
| 1500 | 4,834 tok/s | 49.3 / 48.3 / 52.2 | same |
| 3000 | 4,879 tok/s | 48.9 / 60.8 / 53.2 | same |

All three end at ~20.0 GB used: the cache refills to the ceiling, so the reserve number
stops mattering once the profile covers every pair. Kept at 700 for start-up headroom.

### 5. Rejected variants

| variant | result |
|---|---|
| `--batch-groups 4` | 70–77 rows/s, worse than 2 |
| `--layer-split 28` | median 31.6–33.7, worse (GPU0 busier, total slower) |
| `--spec 3` | no gain |
| `STRATA_BATCH_SIDE_MIXER / QSA_STREAM_OPT / SLOT_RUNS` | Volta-table defaults; no effect on sm_75 |
| drafter on CUDA0 (`STRATA_PW_WITH_BATCH=1` + `STRATA_MTP_STAGE0=1`) | batch median 33.8, prefill 1.0 s: worse (expert cache squeezed) |
| `STRATA_SLOT_READ/WIDE/AHEAD` | slot reads run ~240 tok/s here vs ~2,400 on the prompt path |

## Where the GPUs are not saturated

- Prefill is saturated: GPU0 util 93% / 185 W peak, GPU1 84% / 260 W peak.
- Batch decode sits at GPU0 53%, GPU1 60%. Each window is stage0 -> stage1 and cannot
  overlap within the window: `GPU-reach wait` is a constant 6.5 ms of the 11.7 ms window.
  The pipelined groups overlap *different* windows, but the verdict dependency leaves this
  much idle. Breaking it needs a source change (batch windows across stages), which upstream
  tracks as open work (#3794, #5867).

## MTP and weights

- MTP is active: 81–85% acceptance (`35/43`, `41/48`), 84.9% over a pipelined batch run.
- DFlash2 is Flash-Next only; it does not apply to Qwen4.
- `SC117 abliterated UD-Q4_K_XL` (~5.49 bpw) is the best fit for 2x2080Ti / 4x128K.
  The non-uncensored reference is unsloth `UD-Q4_K_XL` (~14.4M downloads).

## Serve layer

`terminal/serve` was upgraded from the 0.1.60.1 serve to the 0.2.29 source and carries the
#7966 prefix-reuse splice (three patches from `pkailas`' gist), with
`STRATA_QWEN4_RESIDENT_SPLICE=1` for the self-built `strata` binary whose basename does not
match `is_strata_q4_exe`. Resident tests: 46 unit + 36 e2e pass.

Measured: a 25,051-token cold read takes 5.9 s; the next turn reuses 25,051 of 25,077
tokens (184 ms). 104K prompts splice 98,304 tokens (the 16,384-token periodic checkpoint
spacing) and read the remainder.

## Rollback

- `~/backups/strata/piped-concurrent-20261208/` - config before/after and the README.
- `~/backups/strata/vram-reserve-20261208/` - reserve and pcie-frac A/B configs.
- `~/backups/strata/serve-reuse-20261208/`, `serve-0.1.60.1-20261208/` - serve layer.
- Restart: `systemctl --user restart strata.service`.

Watch the host: engine RSS ~40 GB, systemd `MemoryHigh=40G` / `MemoryMax=46G`,
`MemoryPeak` 35.7 GB during the tests.
