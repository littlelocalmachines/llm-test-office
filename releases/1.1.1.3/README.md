# Release 1.1.1.3 — common invoice test, group 3

Video: [youtu.be/OmNMHzXemNE](https://youtu.be/OmNMHzXemNE)

The three largest models of the common test — **Qwen3.8 2B Distill, MiniCPM 5 2B, Qwen3.5 2B** — on the same 200 synthetic invoices as groups 1 and 2, clean and with simulated scanner noise, against a rule-based program with no model. Same engine, same prompt, same rules as [1.1.1.1](../1.1.1.1/) and [1.1.1.2](../1.1.1.2/).

**Finding:** MiniCPM 5 2B is the first model in the series to read the whole invoice, line items included (Tier II), as often as the rule-based program: 151 against 142 out of 200; the difference is not statistically significant (paired McNemar test, p = 0.37). On the five basic fields (Tier I) it reads 198 and Qwen3.5 2B 192. Qwen3.8 2B Distill, a distillation built on Qwen3.5 2B, scores 0 under strict scoring: it wrapped its answers in code fences; after stripping them it reads 125. With scanner noise the rule-based program drops from 142 to 55; MiniCPM 5 2B keeps 143 and Qwen3.5 2B 144.

## Numbers in the video

| Model | Tier I clean | Tier I noisy | Tier II clean | Tier II noisy |
|---|---|---|---|---|
| Rule-based baseline (no model) | 142 | 55 | 142 | 6 |
| Qwen3.8 2B Distill | 0 (flexible 125) | 0 (flexible 98) | 0 (flexible 29) | 0 (flexible 10) |
| MiniCPM 5 2B | 198 | 143 | 151 | 35 |
| Qwen3.5 2B | 192 | 144 | 88 | 31 |

Out of 200 invoices. Tier I = five basic fields, Tier II = full invoice with line items. Strict = every field right and exactly the requested JSON; flexible = after stripping code fences and small format slips. Full tables, including speed and running several requests at once: [`RESULTS.md`](RESULTS.md).

## Limits

Single run per cell · the clean run kept per-invoice strict verdicts but **not the raw answers** (the noisy run kept every answer) · no file hash was recorded for Qwen3.8 2B Distill in any of our runs, so its exact file cannot be pinned (`MODELS.json`) · the baseline is optimistic (written by someone who knows the invoice generator) · synthetic English documents only.

## Files

| File | What it is |
|---|---|
| `RESULTS.md`, `results.csv` | Every number, computed from the data |
| `MODELS.json` | Model files per run: file name, size, SHA-256, LM Studio version |
| `HARDWARE.json` | ASUS ProArt PX13 (HN7306), AMD Ryzen AI Max+ 395, 128 GB unified memory |
| `FACTS.json` | Every number said in the video, as data |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and the Turkish text, sentence for sentence |
| `package.zip` | Engine (`llm_test_office/`), raw answers and verdicts (`data/`), baseline. Password `llm-test-office` |
| `RERUN.md` | How to re-score the answers and re-run a model yourself |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
