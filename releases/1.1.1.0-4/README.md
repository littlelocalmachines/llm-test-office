# Release 1.1.1.0-4 — interim video: MiniCPM-V 4.7 1B vs OCR on real invoices

Video: [youtu.be/rsDdM754a1Y](https://youtu.be/rsDdM754a1Y)

Which tool should turn an invoice image into text before a small language model reads it: the archive's ready-made text, an OCR model (MiniCPM-OCR), or a one-billion-parameter vision model (MiniCPM-V 4.7 1B)? Same three small readers and the same real invoices as [1.1.1.0-2](../1.1.1.0-2/) and [1.1.1.0-3](../1.1.1.0-3/): a 261-invoice development set and a 200-invoice second set. Both sets had been opened before, so every result here is exploration, not a verdict.

**Finding:** with Gemma 3 1B the vision model beat the ready-made text but did not beat the OCR model. For invoice text, start with an OCR model.

## Key results

Invoices with all four fields right (development 261 / second set 200):

| Reader | Ready-made text | MiniCPM-OCR | MiniCPM-V 4.7, default (16x) | MiniCPM-V 4.7, light compression (4x) |
|---|---|---|---|---|
| Gemma 3 1B | 43 / 37 | 66 / 52 | 55 / 51 | 59 / 51 |
| Llama 3.2 1B | 73 / 49 | 85 / 53 | 66 / 55 | 76 / 55 |
| Qwen3 1.7B | 78 / 54 | 87 / 61 | 72 / 54 | 86 / 58 |

- The gain over ready-made text is significant only with Gemma 3 1B (4x setting, both sets: p = 0.026 and 0.020, paired McNemar).
- The light-compression setting was ahead of the default in four of six comparisons and tied in two.

## Limits

Both sets opened before (exploration) · one generic prompt ("Extract the text in the image.") · one example is one example: the area-code case in the video is not a general rule · speed measured on a server GPU (A100), not an office computer.

## Data

Real-document results use the DocILE benchmark (Šimsa et al., ICDAR 2023, arXiv:2302.05658) as an evaluation set only, under the research-access terms stated on the dataset page. No document, page image, OCR text or annotation from DocILE is redistributed; only aggregate scores are reported. The dataset organizers have been informed in writing of how the data is used, and published material will be updated in line with any guidance they provide.

## Files

| File | What it is |
|---|---|
| `FACTS.json` | The measurements behind the video, as data |
| `MODEL_ARCHIVE.json` | The MiniCPM-V 4.7 1B weight files: SHA-256 (equal to the Hugging Face LFS id) and repository commit |
| `PREREGISTRATION.sha256` | SHA-256 of the pre-registration, written before the run (the document contains internal names and is not published) |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and the Turkish source text |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
