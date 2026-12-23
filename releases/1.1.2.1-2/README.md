# Release 1.1.2.1-2 — custom test: Gemma 3 1B, part 2 of 2 (the reader)

Video: [youtu.be/V533NGaLVa0](https://youtu.be/V533NGaLVa0) · Part 1: [1.1.2.1-1](../1.1.2.1-1/)

How far does the same one-billion-parameter model go on real scanned invoices when everything around it gets better? Gemma 3 1B (Google), no fine-tuning, on 300 real invoices. An invoice counts only when all four fields (number, date, total, seller) are right.

**Finding:** from 27 to 108 of 300 on the sealed test, with the model unchanged. The biggest single jump came from replacing the archive's ready-made text with an OCR model. Exploration after the sealed test reached 134.

## The ladder

| Step | Right of 300 | Status |
|---|---|---|
| Gemma alone, ready-made text | 27 | recount of saved answers, not pre-registered |
| + correction layer | 44 | sealed test |
| + candidate list (the model picks instead of searching) | 65 | sealed test |
| + OCR model as reader (MiniCPM-OCR) | 108 | sealed test (51 fixed, 8 broken) |
| + majority vote of five readers | 129 | exploration, rules not locked in advance |
| + software for the seller's name | 134 | exploration, difference not significant |

- Other sealed readers: Qwen3.5-VL 2B 95, two readers' texts together 102.
- Where it stops: the seller's name, 48.4% right (107 of 221) with five readers. With human-verified text it was 47.5%: the open problem is deciding who the seller is, not reading.
- Two readers that must agree: unnoticed errors 192 → 44, with 61.7% of invoices sent to a human.

## Limits

One language and one currency · the sealed invoices had been seen once when the last two steps were tried, so those are not independent tests · running time and memory of all five readers together were not measured.

## Data

Real-document results use the DocILE benchmark (Šimsa et al., ICDAR 2023, arXiv:2302.05658) as an evaluation set only, under the research-access terms stated on the dataset page. No document, page image, OCR text or annotation from DocILE is redistributed; only aggregate scores are reported. The dataset organizers have been informed in writing of how the data is used, and published material will be updated in line with any guidance they provide.

## Files

| File | What it is |
|---|---|
| `FACTS.json` | The measurements behind the video, as data |
| `PREREGISTRATION.sha256` | SHA-256 of the pre-registration, written before the run (the document contains internal names and is not published) |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and the Turkish source text |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
