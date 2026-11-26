# 1.1.1.4 — results (eleven models, one table)

No new run. Every number below is read from the `results.csv` of the release where the model was published (1.1.1.1, 1.1.1.2, 1.1.1.3, 1.1.1.0-1) by `ozet_surum.py`, then checked against the fact list of the video; none is typed by hand. Raw answers and the engine are in the `package.zip` of each of those releases.

| Model | Published in | Tier I clean (strict) | flexible | vs baseline, McNemar p | Tier I noisy | Tier II clean |
|---|---|---|---|---|---|---|
| Rule-based baseline (no model) | — | 142 | — | — | 55 | 142 |
| MiniCPM 5 2B | [1.1.1.3](../1.1.1.3/) | 198 | 198 | < 0.001 | 143 | 151 |
| Qwen3.5 2B | [1.1.1.3](../1.1.1.3/) | 192 | 192 | < 0.001 | 144 | 88 |
| LFM2.5 1.2B Instruct | [1.1.1.2](../1.1.1.2/) | 161 | 161 | 0.029 | 103 | 12 |
| LFM3 1.7B | [1.1.1.0-1](../1.1.1.0-1/) | 156 | 156 | 0.156 | 102 | 85 |
| MiniCPM 5 1B | [1.1.1.1](../1.1.1.1/) | 147 | 147 | 0.649 | 91 | 0 |
| SmolLM2 1.7B Instruct | [1.1.1.1](../1.1.1.1/) | 127 | 127 | 0.119 | 91 | 4 |
| Qwen3 1.7B | [1.1.1.2](../1.1.1.2/) | 99 | 107 | < 0.001 | 68 | 5 |
| LFM2 1.2B | [1.1.1.2](../1.1.1.2/) | 77 | 78 | < 0.001 | 56 | 0 |
| Gemma 3 1B | [1.1.1.1](../1.1.1.1/) | 0 | 140 | < 0.001 | 0 | 0 |
| Llama 3.2 1B Instruct | [1.1.1.1](../1.1.1.1/) | 0 | 3 | < 0.001 | 0 | 0 |
| Qwen3.8 2B Distill | [1.1.1.3](../1.1.1.3/) | 0 | 125 | < 0.001 | 0 | 0 |

Out of 200 invoices. Strict = every field right and exactly the requested JSON; flexible = after stripping code fences and small format slips. McNemar p compares the model with the baseline invoice by invoice (Tier I clean); a p below 0.05 is reported as a clear difference. LFM3 1.7B was run after the three groups (5 November 2026), with the same engine and invoices.

## Summary measures said in the video (ten models of the three groups)

| Measure | Value |
|---|---|
| Models above the baseline on Tier I clean | 4 (clearly, p below 0.05: 3) |
| Models at strict zero on Tier I | 3 (two of them because of code fences) |
| Spearman rank correlation, parameters vs Tier I strict | 0.337 |
| Same family, bigger: MiniCPM 5 1B → 2B, Tier I | 147 → 198 |
| Same size, newer version: LFM2 → LFM2.5 1.2B, Tier I | 77 → 161 |
| Distillation: Qwen3.5 2B → Qwen3.8 2B Distill, Tier I strict | 192 → 0 (flexible 125) |
