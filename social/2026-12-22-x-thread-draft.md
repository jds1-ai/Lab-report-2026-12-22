# X Thread Draft — 2026-12-22 Seven-Day Multi-Engine Lab Coverage Update

Verified GitHub `twitter_username` handles (checked via GitHub API `2026-12-22`): `@Alibaba_Qwen`, `@ggml_org`, `@SergiiioBS`, `@turboderp_`, `@coldniko`, `@ashxhart`, `@unslothai`, `@UXLfoundation`, `@nousresearch`, `@jianyu_neo` (owner `@aisysit`). Corporate handles `@NVIDIAAI` and `@IntelAI` are not listed on GitHub (`twitter_username` is unset on `NVIDIA` and `intel`). (`jesdga95`, `nxtlvlyt`, `MiaAI-Lab`, `vogeligor-oss`, and `mrkizildag` list no X handle on GitHub.)

---

## Option 1 — Single Post with GitHub Link & Handles (<=280 X-weighted chars)

### Main Post
```text
7-day lab update across @IntelAI Arc, @NVIDIAAI RTX/DGX Spark: @SergiiioBS xe-serve (#366, #199), @UXLfoundation oneDNN#6867, @ggml_org llama.cpp#35259, @coldniko Strata v0.2.37, @turboderp_ ExLlamaV3#781. Data: https://github.com/jds1-ai/Lab-report-2026-12-22
```

### Optional Reply 1 (Rendered Pages Report + Remaining Handles + Attribution)
```text
Full report, 33 CSV/JSON receipts, @ashxhart TensorFold, @nousresearch hermes-agent#173701, @jianyu_neo #35259 review, @Alibaba_Qwen @unslothai, plus Dec 15 memtester PROVISIONAL caveat:
https://jds1-ai.github.io/Lab-report-2026-12-22/posts/2026-12-22-multi-engine-coverage-update/
By jds1-ai (@aisysit) w/ Claude, AGY, Hermes & Codex.
```

---

## Option 2 — Reach-Optimized 2-Post Drop (<=280 X-weighted chars, links in Reply 1)

### Post 1 (Attach summary table/chart screenshot)
```text
7-day lab update (@IntelAI Arc, @NVIDIAAI RTX/Spark):
- @SergiiioBS xe-serve: #366 merged, #199 repeat 3/3 differ
- @coldniko Strata v0.2.37 + DFlash 2: 131.3 t/s (pure +25% 32K pp)
- @UXLfoundation oneDNN#6867: 12 combos, 4/8 split
- @ggml_org llama.cpp#35259: approved, CI green
```

### Reply 1 (Links + Remaining Handles + Attribution)
```text
Also @turboderp_ ExLlamaV3#781, Basalt v0.9.0, @ashxhart Spark DSV41, DBlaze-P8, @nousresearch #173701, 26 GH targets (37 actions) + 2 HF posts:
Report: https://jds1-ai.github.io/Lab-report-2026-12-22/posts/2026-12-22-multi-engine-coverage-update/
Repo: https://github.com/jds1-ai/Lab-report-2026-12-22
By jds1-ai w/ Claude, AGY, Hermes & Codex.
```

---

## Option 3 — X Premium Single Long-Form Post

```text
Shared lab update (Dec 15–22): across 8 hardware IDs within 15 tracked @NVIDIAAI, @IntelAI, and CPU verification configs, we logged 33 receipts (29 model/inference runs, 1 synthetic microbench, 3 zero-GPU source/protocol audits), 26 public GitHub targets (37 actions across 8 repos), 2 Hugging Face Discussion #1 benchmark posts, 2 held local audits, and 5 prior-window resolutions:

- Caveat on Dec 15 report: our mixed-DIMM 2x RTX 5060 Ti testbed (ECC off on one controller; Basalt v0.7.3, 164.2 t/s) failed memtester 16G 2 on Dec 17 (131 FAILURE records). No evidence the Dec 13 run was corrupted, but both it and Dec 16–17 Basalt v0.8.0 runs on that host are marked PROVISIONAL, and the host is excluded from scored benchmarking.
- Intel Arc Pro B70/B60 (@Alibaba_Qwen Qwen4, GLM-5.3, NemoChonk, Muse-Glimmer): @SergiiioBS xe-serve progressed v0.15.0 -> main with #189 and #203 merged, #198 fixed, #221 fixed in v0.18.0, #249 merged, and #366 merged (84/84 restart-stable; wide vs ordinary +17% at 16.7K and 49/60 vs 48/60, while ~6% slower vs pre-fix at 16.7K). Qwen4 v0.16.1 vs v0.17.1 AABBA found NO-GAIN (-0.32%/-0.36%). Completed 4-launch #199 repeat on 9d24756c: identical output text within each mode, 3/3 different across serial vs MTP K=2 (live comment updated). Filed #395 on GLM --moe-hot-profile. On @UXLfoundation oneDNN#6867 & @ggml_org llama.cpp#35259 (approved by @jianyu_neo, 24/24 CI green): 12 shape/dtype combinations on 1x B60 (only 3 shapes from observed Qwen4 runs) split 4/8; one BF16 matmul (128x2048x10) sped up 2.3x (0.0869 -> 0.0374 ms, no model throughput measured), normalized error ~1e-8 consistent with rounding; Intel replied Dec 22 planning a perf-model retune.
- NVIDIA & @ashxhart DGX Spark: Moved our ECC 2x 5060 Ti host from 2x ExLlamaV3 v1.7.3 seats to Basalt v0.9.0 (128K seated, 256K MISS; basalt#3255 peer ABBA --adapt-every 0 ran -6.67% slower decode, held locally). Upgraded 2x RTX 3060 to @coldniko Strata v0.2.37 + DFlash 2 selq4 (131.32 t/s; pure v0.2.37 decoded ~1.1% slower while 32K prefill rose +25.0%); GTX 1080 Ti stays held on v0.2.30 pending #10724. Confirmed @turboderp_ ExLlamaV3#781 655K cliff gone in dev aa9c430efe. DBlaze-P8 Wave 1A-S16 matched BF16 (305 vs 307 greedy code rounds; sampled code -11.0%, prose +4.3% paired; both registered predictions missed) and Wave 1B matched Q8_0/BF16 (-1.41% to +1.40% vs stock). On 2x DGX Spark, DSV41 v1.4.2 verified #169/#222 & filed #265 (fixed v1.5.1); v1.5.2 parked after Attempt 5 scorer bug & Attempt 6 memguard kill; PRs #301/#308 followed our #296 audit. Retested @nousresearch hermes-agent#173701 (203/203 tests + live TCP proxy).
- Closed Dec 15 open items: Trial S4 parked Dec 16 with 0 worker runs; transient v0.15.0-rc.2 soak replaced by durable v0.15.0 GA Dec 16.

Full sanitized rollup, CSV/JSON receipts, context-ladder notes (incl. incomplete agent runs), and caveats (jds1-ai / @aisysit with Claude, Google Antigravity, Hermes, and Codex agents):
Report: https://jds1-ai.github.io/Lab-report-2026-12-22/posts/2026-12-22-multi-engine-coverage-update/
Repo: https://github.com/jds1-ai/Lab-report-2026-12-22
```
