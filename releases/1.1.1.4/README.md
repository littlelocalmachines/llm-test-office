# Release 1.1.1.4 — common invoice test, overall evaluation (eleven models)

Video: [youtu.be/qVeImNuZ4VQ](https://youtu.be/qVeImNuZ4VQ)

All eleven small local models of the common test on one table: the ten models of groups 1–3 ([1.1.1.1](../1.1.1.1/), [1.1.1.2](../1.1.1.2/), [1.1.1.3](../1.1.1.3/)) and LFM3 1.7B from the interim video ([1.1.1.0-1](../1.1.1.0-1/)). Same 200 synthetic invoices, same engine, prompt and rules, against a rule-based program with no model.

**Finding:** on the five basic fields (Tier I, clean) four models read more invoices than the rule-based program (142), and three of them clearly (paired McNemar test, p below 0.05): MiniCPM 5 2B 198, Qwen3.5 2B 192, LFM2.5 1.2B Instruct 161. Three models sit at strict zero; two of them (Gemma 3 1B and Qwen3.8 2B Distill) read 140 and 125 invoices once the code fences around their answers are stripped. Size alone gives only a weak hint (Spearman 0.337 between parameters and Tier I score); the controlled comparisons say more: bigger in the same family (MiniCPM 5 1B → 2B: 147 → 198), newer version at the same size (LFM2 → LFM2.5: 77 → 161), distillation (Qwen3.5 2B → Qwen3.8 2B Distill: 192 → 0 strict).

**No new run.** This release reads its numbers from the group releases and checks them against the video's fact list. Full table: [`RESULTS.md`](RESULTS.md).

## Files

| File | What it is |
|---|---|
| `RESULTS.md`, `results.csv` | Eleven-model table and the summary measures said in the video |
| `FACTS.json` | Every number said in the video, as data |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and the Turkish text, sentence for sentence |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |

Raw answers, verdicts, the engine and re-run instructions are in each group release (`package.zip`, `RERUN.md`).
