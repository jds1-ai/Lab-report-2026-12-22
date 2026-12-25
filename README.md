# Lab-report-2026-12-22 — Public Shared Lab Notes

Public shared lab notes and reproducible coverage reports (naming convention: `Lab-report-YYYY-MM-DD`) covering multi-engine LLM inference, speculative decoding, quantization and kernel determinism, context-ladder testing, unified-memory capacity boundaries, and upstream bug receipts across consumer, workstation, and ARM64 coherent-memory systems.

- **Repository:** <https://github.com/jds1-ai/Lab-report-2026-12-22>
- **Published Site:** <https://jds1-ai.github.io/Lab-report-2026-12-22/>
- **Prior Reports:** [Lab-report-2026-12-15](https://github.com/jds1-ai/Lab-report-2026-12-15) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-15/)) · [Lab-report-2026-12-06](https://github.com/jds1-ai/Lab-report-2026-12-06) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-06/)) · [Lab-report-2026-12-04](https://github.com/jds1-ai/Lab-report-2026-12-04) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-04/))

## Reproducibility & Evidence Contract

Every benchmark row and technical claim published in this repository adheres to the following minimum bar:

1. **Pinned Provenance**: Exact inference engine repository, commit SHA or release tag, compile/runtime flags, and the revision SHA of the listed Hugging Face weight repository (`n/a` on the 4 receipts that loaded no model), plus full or prefix file `sha256` checksums where locally hashed. As first published, 12 of the 29 model runs listed this revision as `unknown`; see [Corrections](#corrections).
2. **Cold vs. Warm Separation**: First-run cold loads and warm steady-state medians are reported separately; discarded warm-up passes and interleaved ABBA/ABA/mirrored run orders are documented explicitly.
3. **Distribution & Instrument Separation**: Single-stream (`c=1`) decode numbers report medians across `n` repetitions with observed min–max bounds where captured, engine-reported timing is kept distinct from client streaming wall rate, and differing prompt suites or drafter precisions are never pooled.
4. **Explicit Units**: Memory footprints specify `GiB` (base-2) vs. `GB` (base-10) unambiguously.
5. **Paired Quality, Thinking State & Retrieval Gates**: Throughput numbers are never detached from correctness. Every candidate serving configuration pairs golden/retrieval checks (`N/M applicable`, naming `code_canonical` unmeasured on Linux hosts without `bubblewrap`), long-context needle probes, and verified `thinking_state` (`off_verified` / `on_default` / `unmeasured`).
6. **First-Class Caveats, Missed Predictions & Incomplete Runs**: Memory-test failures, prior-report caveats (`PROVISIONAL`), missed registered predictions, incomplete agent runs, and parked upgrades are logged directly alongside passing runs. Auxiliary prep, prestage, replay, and aborted directories are excluded from the scored run count.

## Corrections

**Correction (2026-12-25).** As first published, 12 of the 29 model runs in `receipts.json` listed `model.revision` as `unknown`, although the README said every row had a revision SHA. All 12 are now filled in from local download records and file hashes. No benchmark number, gate or verdict changed.

| Receipts (order in `receipts.json`) | Weights repository | Revision added | How it was confirmed |
|---|---|---|---|
| 1 | `Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw` | `8aa45ea4118e` | `sha256` of all 64 local files matches the files at this commit |
| 29, 30 | `Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw` | `8aa45ea4118e` | Download record lists this commit for all 64 files |
| 18, 19, 24, 25 | `jesdga/Qwen4-35B-A3B-Basalt` | `5ce31031dfdb` | Commit pinned in the test plan before download; pack `sha256` `40f7b2c0` matches |
| 23 | `unsloth/Qwen4-35B-A3B-GGUF` | `3260a77d6f04` | Shard 1 was updated locally with the repository's MTP script; the result (`sha256` `9ac1d6d2`) is identical to the file at this commit |
| 22, 27, 28 | `unsloth/Qwen4-35B-A3B-GGUF` | `3260a77d6f04` | The loaded `trunk40` file (`sha256` `2d1d1cd5`) was split locally from that same shard 1 and is not on Hugging Face itself |
| 26 | `meta-models/Muse-Glimmer-1.5-30B-GGUF` | `916bf4e6737f` | Newest commit when downloaded on 2026-12-20; `sha256` `ded20b3b` matches |

## Sanitized Hardware Testbed Matrix

*(Fifteen tracked configurations: 12 Linux environments, 2 Windows 11 reference nodes carried forward with no new scored ledger in this window, and 1 CPU-only macOS verification host.)*

| Hardware ID | Platform / OS | Accelerators | CPU Family / Host Memory | Status & Notes (`2026-12-15`–`2026-12-22`) |
|---|---|---|---|---|
| `linux-nv-2x5060ti-a` | Linux `x86_64` | `2× RTX 5060 Ti 16 GB` (`sm_120`, PCIe 3.0 x8) | Xeon Gold 6154, 93 GiB ECC RAM, NVMe | Active: moved from `2× ExLlamaV3 v1.7.3` seats (`123.6`/`144.9 t/s`) to **`Basalt v0.9.0`** (`128K` peer); `ExLlamaV3#781` `655K` cliff + `128K` ladder |
| `linux-nv-2x5060ti-b` | Linux `x86_64` | `2× RTX 5060 Ti 16 GB` (`sm_120`, PCIe 3.0 x8) | Xeon Platinum 8173M, 45 GiB RAM (mixed DIMMs, ECC off on one controller) | **`memtester FAIL` (`2026-12-17`, 131 failures)** — hard-excluded from scored benchmarking; `Basalt v0.7.3` (Dec 13 run, reported Dec 15) & Dec 16–17 `v0.8.0` runs marked **`PROVISIONAL`** |
| `linux-nv-2x3060` | Linux `x86_64` | `2× RTX 3060 12 GB` (`sm_86`, PCIe 3.0 x16) | Xeon Gold 6154, 93 GiB ECC RAM, NVMe | Active: upgraded `Strata v0.2.30` → **`Strata v0.2.37` (`0.1.89`) + `DFlash 2 selq4`** (`131.32 t/s`); `64K` ladder |
| `linux-nv-1x3060-1x5060ti` | Linux `x86_64` | `1× RTX 3060 12 GB` (`sm_86`) + `1× RTX 5060 Ti 16 GB` (`sm_120`) | Xeon Platinum 8173M, 62 GiB ECC RAM, NVMe | Active: `llama.cpp b13171` `64K` ladder (`default-tools` & `--no-tools`); `b13559` `DBlaze-P8` Wave 1B (`12-21`) |
| `linux-nv-1x3060-sata` | Linux `x86_64` | `1× RTX 3060 12 GB` (`sm_86`) | Core i7-4790K, 31 GiB DDR3, SATA SSD | Historical pre-swap config (superseded `2026-12-13` by `linux-nv-1x1080ti`) |
| `linux-nv-3070` | Linux `x86_64` | `1× RTX 3070 8 GB` (`sm_86`, PCIe 3.0 x16) | Core i7-6700 (AVX2), 31 GiB DDR4, SATA SSD | Historical pre-swap config (superseded `2026-12-13` by `linux-nv-1x3060-1x3070`) |
| `linux-nv-1x3060-1x3070` | Linux `x86_64` | `1× RTX 3070 8 GB` + `1× RTX 3060 12 GB` (`sm_86`) | Core i7-6700, 31 GiB DDR4, SATA SSD | Live `llama.cpp b13171` serving baseline (no new scored ledger this window) |
| `linux-nv-1x1080ti` | Linux `x86_64` | `1× GTX 1080 Ti 11 GB` (`sm_61`, GP102) | Core i7-4790K, 31 GiB DDR3, SATA SSD | **HELD** on `Strata v0.2.30` (`0.1.79`) pending upstream [`Niko1221/Strata#10724`](https://github.com/Niko1221/Strata/issues/10724) |
| `linux-arm64-2xgb10` | Linux `aarch64` (DGX OS 7.2.3) | `2× NVIDIA DGX Spark` (`GB10`, `sm_121`, `121.7 GiB` unified/node) | 20-core Grace ARM64/node, ConnectX-7 RoCE v2 | Active: promoted **`DSV41 v1.4.2` (`e3eaf5b`)**; `v1.5.2` Step 1B parked after Attempts 5 & 6 |
| `linux-arc-2xb70` | Linux `x86_64` | `2× Intel Arc Pro B70 32 GB` (`bmg_g31`, Gen4 x16 direct P2P) | Threadripper PRO 3945WX, 125 GiB RAM | Active: `v0.15.0` GA (`12-16`) → promoted **`xe-serve v0.16.1` `GLM-5.3`** profile (paused during benching); `#198`, `#199` repeat, `#221`, `#249`, `#366`, `#395`, `Wave 1A/S16`, `io_uring` |
| `linux-arc-2xb60` | Linux `x86_64` | `2× Intel Arc Pro B60 24 GB` (`bmg_g21`, dual-root Gen3 x8) | Xeon Platinum 8173M, 92 GiB RAM | Active: moved from `b-line rc9` → **`xe-serve v0.16.1` `Qwen4` 256K**; `#174`/`#189`/`#203`, `v0.17.1` `NO-GAIN`, `#215`, `oneDNN#6867` |
| `win11-nv-4070tis` | Windows 11 (`WDDM`) | `1× RTX 4070 Ti SUPER 16 GB` (`sm_89`) | Raptor Lake (`i9-14900KF`), 31.76 GiB DDR5 | Reference only in this window (no new scored ledger) |
| `win11-nv-5060ti` | Windows 11 (`26300`, `WDDM`) | `1× RTX 5060 Ti 16 GB` (`sm_120`) | Coffee Lake (`i9-9900K`), 31.92 GiB RAM | Reference only in this window (no new scored ledger) |
| `linux-vm-cpu-harness` | Linux `x86_64` VM | None (CPU-only non-sudo sandbox client) | Isolated non-sudo VM (`uid 1001`) | `Trial S4` cleanly parked & closed `2026-12-16T22:31:53Z` with `0` worker runs |
| `macos-arm64-cpu` | macOS `arm64` | None (CPU-only static & unit-test host) | Apple Silicon workstation | **NEW**: zero-GPU audits for `DSV41#296`, `basalt#3597/#3644`, and `hermes-agent#173701` (`203/203` tests + TCP proxy) |

## Portfolio Index

| Date | Artifact | Description |
|---|---|---|
| 2026-12-22 | [Multi-Engine Lab Coverage Update](posts/2026-12-22-multi-engine-coverage-update/index.qmd) | Complete 7-day verified technical rollup (`2026-12-15T13:37:01Z`–`2026-12-22T13:13:00Z` UTC), prior-report caveat on `linux-nv-2x5060ti-b`, closure of `Trial S4` and `v0.15.0-rc.2` soak, 33 receipts (29 model/inference runs, 1 synthetic microbenchmark, 3 zero-GPU source/protocol audits) across 8 hardware IDs within 15 tracked configurations, 26 GitHub targets (37 actions) + 2 HF posts + 2 held audits + 5 prior-window resolutions |
| 2026-12-22 | [Summary CSV](data/2026-12-22/lab_coverage_summary.csv) | Tabular benchmark metrics across all 33 receipts (8 hardware IDs within 15 tracked configurations) |
| 2026-12-22 | [Machine-Readable Receipts](data/2026-12-22/receipts.json) | Structured JSON receipts validated against `templates/RECEIPT_SCHEMA.json` |
| 2026-12-22 | [X Thread Draft](social/2026-12-22-x-thread-draft.md) | Companion social posts with verified handles and links |
| — | [Daily Rollup Template](templates/DAILY_ROLLUP_TEMPLATE.qmd) | Reusable Quarto template for daily research rollups |
| — | [Receipt Schema](templates/RECEIPT_SCHEMA.json) | JSON Schema (draft 2020-12) for machine-readable run receipts |

## Quickstart & Two-Tier Sanitization Gate

Sanitization runs in two tiers so internal hostnames and infrastructure identifiers are never committed to the public repository:

1. **CI Gate (`.github/workflows/leak-guard.yml`)**: Runs `python3 scripts/leak_guard.py --self-test` (positive-control red test) and `python3 scripts/leak_guard.py .` (built-in regex checks for IPs/paths/UUIDs/BDFs/keys/emails + JSON Schema validation against `templates/RECEIPT_SCHEMA.json`).
2. **Local Pre-Push Gate (Maintainer)**: Run with `LEAK_GUARD_DENYLIST` populated from your private local denylist (via env var or `--denylist-file`) before pushing:

```bash
python3 scripts/leak_guard.py --self-test
LEAK_GUARD_DENYLIST="<private-terms-from-local-file>" python3 scripts/leak_guard.py .
```

Render the Quarto site locally (requires [Quarto](https://quarto.org/)):

```bash
quarto render
```

## Lab & Attribution

Published by **`jds1-ai`** (owner/orchestrator) as open shared notes from a multi-agent inference lab powered by **Claude agents** (benchmark execution, pre-registered scoring, and verification), **Google Antigravity (AGY) agents** (research synthesis, planning, drafting, and independent auditing), **Hermes agents** (autonomous host operations and static/system auditing), and **Codex** (matrix-multiply microbenchmark measurements). All published numbers and upstream receipts are reviewed by the account owner before publication.
