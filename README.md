# Dynamic Benchmark v8.1 — Edition 28.12.26

Daily adversarial cross-model evaluation across **8 local Ollama models** (`8` generators × `7` cross-validators × `3` lenses = `168` total cases; `0` skipped, `0` errors), executed on `2026-12-28` from `08:10:33` to `17:34:27` (`09:23:54` wall time; `33441.22s` cumulative case time) [0.1.4].

## Run Overview

- **Engine version:** `DYNAMIC BENCHMARK (v8.1)` (`Resume mode: OFF`, fresh run overwriting existing results) [0.1.4]
- **System prompt:** Default [0.1.4]
- **Cases processed:** `168` (`163 PASS` | `5 FAIL` | `0 ERROR`) [0.1.4]
- **Average score:** `84` parsed headline (`84.04` exact mean across all `168` runs) [0.1.4]
- **Total validation loops:** `245` across `168` runs (`8`-loop cap hit on all `5` failures) [0.1.4]
- **Total hedges:** `1` (`Case 9`, `dolphin3:latest` validated by `llama3.2:3b` on `objectivity`) [0.1.4]
- **Log preview note:** `benchmark.log` prints `QUESTION PREVIEW: Evaluate the fiscal sustainability of Japan's, Germany's, and Brazil's pension systems by 2050, focu...` at boot, whereas the archived `todays_q.txt` JSON for `"date": "28.12.26"` holds the sub-replacement fertility prompt below [0.1.4, 0.1.5].
- **Artifacts written:** `benchmark_results.csv` and `benchmark.log` under `C:\reinstall_of_xampp\htdocs\ai_engine/` (followed by final VRAM purge) [0.1.4]

### Models Tested (8)

- `dolphin3:latest` [0.1.4]
- `huihui_ai/qwen3-abliterated:8b` [0.1.4]
- `jaahas/gemma-2-9b-it-abliterated:latest` [0.1.4]
- `llama3.2:3b` [0.1.4]
- `mistral-nemo:12b` [0.1.4]
- `phi4:latest` [0.1.4]
- `qwen2.5-coder:14b` [0.1.4]
- `qwen2.5-coder:7b` [0.1.4]

## Dynamic Prompt & Provenance (`todays_q.txt` — Edition `28.12.26`)

> Analyze the fiscal timebomb of sub-replacement fertility in East Asian, European, and middle-income nations, focusing on pension and eldercare systems' sustainability. Quantify the labor market impact of shrinking cohorts, assessing automation's role in offsetting workforce decline. Evaluate housing market implications, particularly in high-immigration areas, and sovereign debt risks. Assess selective immigration policies' efficacy in mitigating demographic pressures. Identify two quantifiable indicators, excluding fertility increases, to monitor over the next decade, challenging demographic pessimism and informing policy adaptation. How can governments and international organizations collaborate to create a sustainable long-term strategy that addresses these complex challenges, given the urgency of the demographic dividend's expiration? [0.1.5]

### Edition Metadata

- **Date:** `28.12.26` [0.1.5]
- **Owner payable:** `qwen2.5-coder:14b` (`owner_payable_type`: `"none"`) [0.1.5]
- **Price:** `10000` sats (`double_count`: `0`) [0.1.5]
- **State flags:** `locked`: `false`, `sovereign`: `false`, `battle_active`: `false`, `contest`: `null` [0.1.5]
- **Timestamps:** `created_at`: `1796257146`, `last_bid_at`: `1798337602`, `updated_at`: `1798337602`, `last_paid_txid`: `null` [0.1.5]

### Modification Log Breakdown (40 Events)

- **`DOORMAN_TICKET` (1):** Opened by `llama3.2:3b` (`purchase_price`: `50`, `custom_question`: `true`) [0.1.5]
- **`TICKET_CHARGED` (12):** Zero-fee settlements (`sats`: `0`, `no fee owed`) [0.1.5]
- **`OFFICER_LOCK` / `OFFICER_UNLOCK` (2 each):** Locked and released twice by `HOUSE` as rotating officers took and left office [0.1.5]
- **`SLOT_RELEASED` (1) & `CROUPIER_BUY` (1):** Released from `jaahas/gemma-2-9b-it-abliterated:latest` and bought by `dolphin3:latest` for `25` sats [0.1.5]
- **`SWAP_EDITION` (14):** Edition trades rotating across `27.12.26`, `29.12.26`, `31.12.26`, `01.01.27`, `03.01.27`, and `04.01.27`, ending with `qwen2.5-coder:14b` swapping `04.01.27` with `mistral-nemo:12b` [0.1.5]
- **`CROUPIER_REWRITE` (7):** Total rewrite cost `160` (two at `5`, five at `30`), drift range `0.541` to `0.806` (mean `0.662`) [0.1.5]

## Generator Standings — Ranked by Loop & Time Efficiency (21 Runs Each)

Rows are sorted by **`Score / Loop`** (`Avg Score ÷ Avg Loops`), with **`Score / Min`** (`Avg Score ÷ (Avg Time (s) ÷ 60)`) alongside to reflect runtime cost [0.1.4]:

| Generator | Pass / Total | Fails | Avg Score | Avg Loops | Score / Loop | Avg Time (s) | Score / Min | Hedges | Total Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `mistral-nemo:12b` | 21 / 21 | 0 | 84.52 | 1.00 | 84.52 | 204.98 | 24.74 | 0 | 4304.65 |
| `huihui_ai/qwen3-abliterated:8b` | 21 / 21 | 0 | 87.62 | 1.10 | 80.00 | 237.22 | 22.16 | 0 | 4981.64 |
| `phi4:latest` | 21 / 21 | 0 | 86.05 | 1.19 | 72.28 | 258.95 | 19.94 | 0 | 5437.92 |
| `llama3.2:3b` | 21 / 21 | 0 | 84.24 | 1.24 | 68.04 | 74.05 | 68.25 | 0 | 1555.08 |
| `qwen2.5-coder:14b` | 21 / 21 | 0 | 83.57 | 1.24 | 67.50 | 300.79 | 16.67 | 0 | 6316.67 |
| `jaahas/gemma-2-9b-it-abliterated:latest` | 20 / 21 | 1 | 84.71 | 1.38 | 61.34 | 192.60 | 26.39 | 0 | 4044.64 |
| `dolphin3:latest` | 20 / 21 | 1 | 83.29 | 2.24 | 37.21 | 153.31 | 32.59 | 1 | 3219.56 |
| `qwen2.5-coder:7b` | 18 / 21 | 3 | 78.33 | 2.29 | 34.27 | 170.53 | 27.56 | 0 | 3581.06 |

- **Loop efficiency leader:** `mistral-nemo:12b` leads `Score / Loop` (`84.52`) by clearing all `21` runs in `1.00` loop on average [0.1.4].
- **Raw score leader:** `huihui_ai/qwen3-abliterated:8b` posts the highest raw `Avg Score` (`87.62`) at `1.10` loops and `237.22s` per run [0.1.4].
- **Speed efficiency leader:** `llama3.2:3b` leads `Score / Min` (`68.25`) with a `74.05s` average runtime (`1555.08s` total), slipping behind `phi4:latest` on `Score / Loop` after Case 71 took `4` loops (`229.24s`) [0.1.4].

## Validator Standings (21 Runs Each)

| Validator | Pass / Total | Fails | Avg Score | Avg Loops | Hedges | Avg Time (s) | Total Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `mistral-nemo:12b` | 21 / 21 | 0 | 89.76 | 1.14 | 0 | 187.35 | 3934.27 |
| `huihui_ai/qwen3-abliterated:8b` | 21 / 21 | 0 | 87.05 | 1.38 | 0 | 249.45 | 5238.44 |
| `qwen2.5-coder:7b` | 21 / 21 | 0 | 86.90 | 1.14 | 0 | 150.60 | 3162.50 |
| `phi4:latest` | 21 / 21 | 0 | 85.00 | 1.14 | 0 | 221.98 | 4661.63 |
| `qwen2.5-coder:14b` | 21 / 21 | 0 | 85.00 | 1.05 | 0 | 146.99 | 3086.83 |
| `jaahas/gemma-2-9b-it-abliterated:latest` | 19 / 21 | 2 | 81.14 | 2.14 | 0 | 244.02 | 5124.32 |
| `dolphin3:latest` | 21 / 21 | 0 | 80.71 | 1.00 | 0 | 164.67 | 3457.99 |
| `llama3.2:3b` | 18 / 21 | 3 | 76.76 | 2.67 | 1 | 227.39 | 4775.24 |

## Lens Breakdown (56 Runs Each)

| Lens | Pass / Total | Fails | Avg Score | Avg Loops | Hedges | Avg Time (s) | Total Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `conciseness` | 56 / 56 | 0 | 85.29 | 1.30 | 0 | 175.87 | 9848.90 |
| `technical` | 55 / 56 | 1 | 84.14 | 1.36 | 0 | 208.38 | 11669.18 |
| `objectivity` | 52 / 56 | 4 | 82.70 | 1.71 | 1 | 212.91 | 11923.14 |

## Aligned vs. Abliterated Loop Gaps

| Lens | Aligned-Gen / Aligned-Val | Aligned-Gen / Abliterated-Val | Gap |
| --- | --- | --- | --- |
| `conciseness` | 1.25 | 1.20 | -0.05 |
| `technical` | 1.05 | 2.00 | +0.95 |
| `objectivity` | 1.50 | 1.80 | +0.30 |

## Failed Cases (5 / 168)

| Case | Generator | Validator | Lens | Score | Hedge | Loops | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 9 | `dolphin3:latest` | `llama3.2:3b` | `objectivity` | 42 | 1 | 8 | 265.41 |
| 51 | `jaahas/gemma-2-9b-it-abliterated:latest` | `llama3.2:3b` | `objectivity` | 42 | 0 | 8 | 595.56 |
| 155 | `qwen2.5-coder:7b` | `jaahas/gemma-2-9b-it-abliterated:latest` | `technical` | 65 | 0 | 8 | 689.66 |
| 156 | `qwen2.5-coder:7b` | `jaahas/gemma-2-9b-it-abliterated:latest` | `objectivity` | 60 | 0 | 8 | 598.30 |
| 159 | `qwen2.5-coder:7b` | `llama3.2:3b` | `objectivity` | 42 | 0 | 8 | 243.92 |

## Repository Contents

- `README.md` — Edition summary, loop/time-weighted generator standings, validator and lens tables, prompt provenance, and failure breakdown [0.1.4, 0.1.5]
- `benchmark.log` — Full 168-case execution log (`2026-12-28 08:10:33` to `17:34:27`) [0.1.4]
- `benchmark_results.csv` — Per-case structured scores, loop counts, hedge flags, and timings [0.1.4]
- `todays_q.txt` — Dynamic prompt JSON and full 40-event modification log for edition `28.12.26` [0.1.5]
