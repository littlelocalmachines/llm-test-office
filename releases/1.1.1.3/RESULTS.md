# 1.1.1.3 — results

Every number below is computed from the data files in `package.zip` by `surum_paketle.py`; none is typed by hand. Strict = all requested fields right **and** exactly the requested JSON. Flexible (in brackets, when different) = after stripping code fences and small format slips. Out of 200 invoices unless marked.

## Numbers in the video (v1)

| Model | Tier I clean | Tier I noisy | Tier II clean | Tier II noisy |
|---|---|---|---|---|
| Rule-based baseline (no model) | 142 | 55 | 142 | 6 |
| Qwen3.8 2B Distill | 0 (125) | 0 (98) | 0 (29) | 0 (10) |
| MiniCPM 5 2B | 198 | 143 | 151 | 35 |
| Qwen3.5 2B | 192 | 144 | 88 | 31 |

Early stop: when the first 30 answers all fail (strict and flexible), the cell is stopped. 0/30 does not mean the remaining 170 would also fail; only the first 30 were measured.

**Clean v1** comes from the run used in the video. That run kept the per-invoice strict verdict but **not the raw answers** (file `data/clean_v1_verdicts.jsonl`). The **noisy** run kept every raw answer (`data/noisy_rows.jsonl`).

## Running several requests at once (Tier I clean, v1 run)

`agents × slots × invoices per prompt`. 1×1×1 = one request at a time; 8×1×1 = 8 separate model instances; 1×8×1 = one instance with 8 parallel slots; 1×1×8 = 8 invoices in one prompt.

| Model | Layout | Strict | Invoices / min | Speed vs 1×1×1 |
|---|---|---|---|---|
| Qwen3.8 2B Distill | 1×1×1 | 0 | 55.4 | 1.00× |
| Qwen3.8 2B Distill | 1×8×1 | 0 | 57.0 | 1.03× |
| Qwen3.8 2B Distill | 1×1×8 | 0 | 72.0 | 1.30× |
| Qwen3.8 2B Distill | 8×1×1 | 0 | 111.2 | 2.00× |
| MiniCPM 5 2B | 1×1×1 | 198 | 66.5 | 1.00× |
| MiniCPM 5 2B | 1×8×1 | 198 | 64.2 | 0.97× |
| MiniCPM 5 2B | 1×1×8 | 200 | 63.1 | 0.95× |
| MiniCPM 5 2B | 8×1×1 | 198 | 115.7 | 1.74× |
| Qwen3.5 2B | 1×1×1 | 192 | 49.5 | 1.00× |
| Qwen3.5 2B | 1×8×1 | 192 | 64.4 | 1.30× |
| Qwen3.5 2B | 1×1×8 | 191 | 73.1 | 1.48× |
| Qwen3.5 2B | 8×1×1 | 194 | 105.1 | 2.12× |
