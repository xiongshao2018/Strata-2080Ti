# vLLM + Qwen3.8-27B 本机验证（2026-11-25）

## 结论

- **vLLM 不能替代 strata 跑 282B 模型**：vLLM 的 Qwen4Exp 实现要求 SM90/SM100 + expert parallel，
  且 IQ3_S 权重 83 GB、官方 BF16 360 GB，都远超本机 44 GB 显存；vLLM 没有 expert streaming。
- **vLLM 只能跑 27B 稠密模型**。上游 vLLM 0.34 实测 32K prefill 250 tok/s、decode 29 tok/s，
  明显落后 strata 的 2194 tok/s / 69 tok/s。
- **专用 fork 是唯一有竞争力的 vLLM 路线**（`weicj/vLLM-2080Ti-Definitive`）：
  其公开数据 27B INT4 + MTP4 为 4K 1432/116、32K 1247/110，解码超过 strata，
  但 prefill 仍低约 43%，且 27B 稠密模型与 282B-A27B MoE 不是一个质量量级。
- 定位建议：**strata 继续做主力**；vLLM+27B 最多做“快而小”的旁路，不能“替代并超越”。

## 测试环境

- 2x RTX 2080 Ti 22 GB（sm75）+ NVLink，i9-14900KF，62 GiB RAM，Ubuntu 24.04，kernel 7.0
- 驱动 595.99.02（CUDA 13.2），`/usr/local/cuda-13.0` 可用，GCC 13.3
- 权重：`RedHatAI/Qwen3.8-27B-INT4`（W4A16 g128，19.5 GB）；测试副本已清理
- 上游 vLLM 0.34.0 + torch 2.14.0+cu130，venv `~/venvs/vllm`

## strata 基线（实测，thinking off，greedy）

| 场景 | 速度 | TTFT |
|---|---:|---:|
| chat decode | 75.3 tok/s | 0.33 s |
| 4K prefill | 1297 tok/s | 3.13 s |
| 16K prefill | 1826 tok/s | 8.82 s |
| 32K prefill | 2194 tok/s | 14.65 s |
| agent decode | 81.8 tok/s | 2.44 s/轮 |
| agent cache 命中 | 69.4% | — |

模型：SC117 IQ3_S（Qwen3.8-Flash-Next，282B 总参 / 512 专家取 10，约 27B 激活），
196K 上下文，KV int8，MTP+spec4。

## 上游 vLLM 0.34（实测）

启动参数：`--tensor-parallel-size 2 --dtype float16 --kv-cache-dtype float16
--max-model-len 32768 --language-model-only`，`VLLM_ATTENTION_BACKEND=TRITON_ATTN`，
未启用 MTP / 投机解码。

| 场景 | 速度 | TTFT |
|---|---:|---:|
| chat decode | 50.8 tok/s | 0.05 s |
| 4K prefill（冷） | 992 tok/s | 4.14 s |
| 4K decode | 46.3 tok/s | — |
| 32K prefill | 250 tok/s | 128.0 s |
| 32K decode | 29.2 tok/s | — |

限制：

- sm75 不支持 FP8 KV（需 SM89+），首次启动即报错，必须 `--kv-cache-dtype float16`。
- 没有 FlashAttention-2，回退 Triton attention；32K prefill 被拉低约 9 倍。
- 首次启动 FlashInfer JIT 编译约 5 分钟（之后有缓存）；权重加载 13.4 s，每卡 8.44 GiB。
- 未启用 MTP/DFlash，解码只有 strata 的 40%–60%。

## vLLM-2080Ti-Definitive（公开数据，同卡型）

| 权重 / 投机 | 上下文 | 4K prefill / decode | 32K prefill / decode |
|---|---|---:|---:|
| INT4 + MTP4 + FP8 KV | 2x229K | 1432 / 116 | 1247 / 110 |
| NVFP4 + DFlash2 | 262K | 1370 / 221 | 1265 / 209 |
| FP8 + MTP4 | 262K | 1624 / 95 | 1394 / 92 |
| Qwen3.6-35B-A3B FP8（参考） | 262K | 6690 / 114 | 5941 / 106 |

注意：DFlash2 的 220 tok/s 使用“高投机命中率的纯文本合成输入”，真实任务会明显下降。

## 构建门槛（未完成 fork 实测的原因）

fork `0.2.2-post3` 要求：CUDA 13.0、torch 2.13.0+cu130、**GCC 15**、kernel >= 7、Ubuntu 26.04+。
本机 CUDA 13.0 与 kernel 7.0 满足，但 GCC 只有 13.3；直接 `./build.sh` 会在主机构建检查处失败。
要用本机跑 fork，需要先装 GCC 15（或改脚本放宽检查），再做源码编译，预计 40–60 分钟。

## 备注

- `RedHatAI/Qwen3.8-27B-INT4` 从 ModelScope 拉取的实际文件 sha256 与仓库 listing 不一致
  （结构校验通过、vLLM 可正常加载）；长期使用建议从 HF 重新校验。
- 本次测试产物（venv 9.5 GB、权重与重复分片 48 GB、fork 源码 4 MB）已于 2026-11-25 清理，
  磁盘占用从 617 GB 回落到 560 GB。
- 基线原始报告：`bench/results/2026-11-25-community-rtx-2080-ti-qwen3-8-flash-next-sc117-iq3-s/`
