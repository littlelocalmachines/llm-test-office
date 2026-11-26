# Release 1.1.1.0-2 — interim video: does better OCR help a small local model on real invoices?

Video: [youtu.be/A9zE7FKdSf8](https://youtu.be/A9zE7FKdSf8)

On real scanned invoices every page has to pass through optical character recognition (OCR) before a text-only model can extract anything. This interim study asks whether a better OCR text changes the result of small local models. Pre-registered before the fresh-set results were seen; paired McNemar tests against the ready-made OCR text.

**Finding: it depends on the model.** On a frozen fresh set of 200 real invoices never used before, a majority vote of three OCR engines lifted MiniCPM 5 1B from 43 to 62 (p = 0.0005) and Qwen3.6 35B from 92 to 110 (p = 0.0001). Llama 3.2 1B moved from 50 to 61 (p = 0.071, not shown here) and Gemma 3 1B from 37 to 46 (p = 0.078); Gemma 3 gave a single-engine signal only with MiniCPM-OCR (51, p = 0.024). Even error-free text carried the 1B models to at most 71 of 200. This openly retracts our 30 October development-set claim ("the bottleneck is the model, not OCR"), which held only for Llama 3.2 1B.

## Key results (200 fresh invoices, all four fields exact: number, date, total, seller)

| Reader model | Ready OCR | DocTR | MiniCPM-OCR | PaddleOCR | Vote of three | Error-free text |
|---|---|---|---|---|---|---|
| MiniCPM 5 1B | 43 | 51 | 54 | 55 | 62 (p = 0.0005) | 67 |
| Qwen3.6 35B | 92 | 102 | 104 | 106 | 110 (p = 0.0001) | 116 |
| Llama 3.2 1B | 50 | 59 | 54 | 56 | 61 (p = 0.071) | 60 (p = 0.021) |
| Gemma 3 1B | 37 | 40 | 51 (p = 0.024) | 43 | 46 (p = 0.078) | 47 |

Coverage before any model (all four values present in the text): ready 136 · DocTR 159 · MiniCPM-OCR 165 · PaddleOCR 171 · error-free 198 of 200. Median OCR time per invoice: DocTR 2.1 s (CPU) · MiniCPM-OCR 13.4 s (GPU) · PaddleOCR 51.3 s (CPU). Every number said in the video is in `FACTS.json`.

## Limits

200-document sample (p above 0.05 means "not shown here", not "no effect") · pipelines tuned on the ready OCR text · error-free text also carries a clean layout · Gemma 3, 288 dpi, noise and LightOnOCR-3 were added after the pre-registration · Qwen3.6 35B used Llama's pipeline.

## Data

Real-document results use the DocILE benchmark (Šimsa et al., ICDAR 2023, arXiv:2302.05658) as an evaluation set only, under the research-access terms stated on the dataset page. No document, page image, OCR text or annotation from DocILE is redistributed; only aggregate scores are reported. The dataset organizers have been informed in writing of how the data is used, and published material will be updated in line with any guidance they provide.

## Files

| File | What it is |
|---|---|
| `FACTS.json` | Every number said in the video, as data |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and the Turkish source text |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
