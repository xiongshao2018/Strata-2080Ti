# Community benchmark on NVIDIA GeForce RTX 2080 Ti

Measured on 2026-11-25 with `tools/strata_bench.py` (suite 1, 3 runs per test, medians with ranges). Speeds are the engine's own timings; first-token times are measured by the client over HTTP. Speed only: no correctness check was run.

## Hardware and software

- GPU and VRAM: NVIDIA GeForce RTX 2080 Ti, 22 GiB VRAM
- CPU: Intel(R) Core(TM) i9-14900KF (24 cores, 32 threads); installed RAM: 62.6 GiB; storage: sda     WDC WD10JPVX-80JC3T0   sata; nvme0n1 ZHITAI TiPlus7100s 2TB nvme
- OS: Linux 7.0.0-43-generic; GPU driver: 595.99.02; CUDA (driver supports up to): 13.2
- Strata: project 0.1.56, commit da227821; engine 0.1.67
- GPU detail (after the run, near idle): power_limit_w=280.00, power_draw_w=76.35, pcie=gen3 x16, pstate=P2, temp_c=61
- Background workloads: not recorded (GPU power limit/draw read above)

## Model and configuration

- Model and quantization: qwen3.8-flash-next-sc117-iq3_s
- Context: 196608 tokens; parallel slots: 1
- Settings: the install's own configuration, unchanged; thinking off for the suite; temperature 0

## Method

Run by `python tools/strata_bench.py --long` against the HTTP API of a Strata server (already running); model loading is not timed. One warm-up chat and a 1K prompt are discarded first. Every prompt starts with a unique tag, so the conversation cache cannot help the fresh-prompt tests.

- short chat: the three questions of `tools/ab_engine.py`, up to 100 new tokens, 3 runs
- 4K / 16K prompts: generated word lists sized by a calibration request, 24 new tokens, 3 fresh prompts each
- agent session: system prompt and four tools, then 5 turns that each add about 1500 words of a project file and continue from the model's own earlier answers (the way agent clients resend a conversation), 64 new tokens per turn, 3 sessions; the cache numbers come from the answer's usage (`cached_tokens`) and timings (`prompt_n`)
- concurrency (when run): N requests sent at the same moment, total tokens over the wall time of the burst, latency over all requests

## Results

| Configuration | Actual prompt tokens | Reused tokens | Generated tokens | Runs | Prompt tok/s median and range | Decode tok/s median and range | TTFT seconds median and range |
| --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| short chat | 46 (43-51) | 0 | 100 (100-100) | 9 | not measured | 75.3 (65.5-98.7) | 0.33 (0.30-0.34) |
| 4K prompt, fresh | 4019 (4019-4019) | 0 (0-0) | 24 cap | 3 | 1297.1 (1295.1-1339.4) | not measured | 3.13 (3.02-3.18) |
| 16K prompt, fresh | 16058 (16058-16058) | 0 (0-0) | 24 cap | 3 | 1826.2 (1825.2-1846.3) | not measured | 8.82 (8.74-8.83) |
| 32K prompt, fresh | 32049 (32049-32049) | 0 (0-0) | 24 cap | 3 | 2193.8 (2189.1-2200.4) | not measured | 14.65 (14.60-14.68) |
| agent session, follow-up turns | 13251 (13248-13292) at the last turn | see below | up to 64 | 3 | see below | 81.8 (72.3-92.2) | 2.44 (1.56-2.86) |

Ranges are the lowest and highest of the runs; `Runs` counts requests that returned a token.

### Agent session (conversation cache)

Cache hit over the follow-up turns: 69.4 % (69.4-69.5); earlier-turn tokens read again per session: 5 (5-5) (earlier turns that the cache did not hold; the 12405 (12405-12406) new tokens of the files are read once); first turn (nothing cached) first token: 1.29 s (1.24-1.30).

| Turn (run 1) | Prompt tokens | Reused | Read | Prompt tok/s | First token (s) | Decode tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 609 | 0 | 609 | 499.8 | 1.242 | 71.9 |
| 1 | 3506 | 621 | 2885 | 1044.6 | 2.805 | 73.2 |
| 2 | 5039 | 3569 | 1470 | 916.5 | 1.637 | 77.2 |
| 3 | 8283 | 5102 | 3181 | 1121.7 | 2.864 | 77.4 |
| 4 | 10494 | 8330 | 2164 | 1046.4 | 2.096 | 82.8 |
| 5 | 13248 | 10538 | 2710 | 1100.5 | 2.513 | 88.1 |

Per-request data: `results.json`. Engine log lines from the start: `engine-log-excerpt.txt` (when this run started the server).

## Correctness and limitations

Not measured: this is a speed suite. The conversation uses the model's own replies, so token counts differ a little between runs. Machine details come from the server, `nvidia-smi`/`rocm-smi` and the OS; background load is not recorded. Total time of the suite: 150 s.
