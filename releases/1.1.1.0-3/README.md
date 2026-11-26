# Release 1.1.1.0-3 — interim video: small vision-language models vs OCR on real invoices

Video: [youtu.be/FoDfn2-kAv0](https://youtu.be/FoDfn2-kAv0)

Can a small vision-language (VL) model that looks straight at a scanned invoice replace OCR, or at least act as a second pair of eyes beside it? Six VL models of up to 5B parameters (LFM3-VL 2B, WeVisOne-VL 2B and 4B, Mage-VL Cowork 4.7B, Granite Vision 4.1 4B, Qwen3.5 2B) in front of three small readers (Llama 3.2 1B, Gemma 3 1B, Qwen3 1.7B), on the same real invoices as [1.1.1.0-2](../1.1.1.0-2/): a 261-invoice development set and a 200-invoice fresh set. Pre-registered before any VL run. Both sets were opened in the OCR study, so every result here is exploration, not a verdict.

**Finding:** no pairing passed the pre-registered rule (beat ready-made OCR on both sets, paired McNemar p below 0.05), and none beat MiniCPM-OCR significantly: 0 of 18 pairings.

## Key results

- **Text quality, no reader** (all four values in the text, dev 261 / fresh 200): ready-made OCR 186 / 136 · MiniCPM-OCR 217 / 165 · PaddleOCR 225 / 171 · Qwen3.5 2B 223 / 173 · LFM3-VL 2B 207 / 170 · Granite Vision 4B 191 / 137 · WeVisOne-VL 4B 220 / 157 · WeVisOne-VL 2B 154 / 104 · Mage-VL 4.7B 6 / 5.
- Best Llama 3.2 1B result on the fresh set: Qwen3.5 2B text, 62 of 200 against 49 with ready-made OCR (p = 0.060, not shown here).
- Gemma 3 1B: 43 → 64 (Qwen3.5 2B text) and 63 (LFM3-VL) on the development set only; 38 and 39 on the fresh set.
- Format matters: Qwen3 1.7B read 69 of 200 with PaddleOCR text but 49 with Qwen3.5 2B text; position-coded WeVisOne-VL 4B text dropped Gemma 3 to 5 of 261.
- Mage-VL Cowork (a computer-use agent build) did not dump text: agent commands on 47 of 606 pages (Ctrl+C on 26, Ctrl+A on 19), reasoning leaked on 606 of 606.
- Second pair of eyes (Llama 3.2 1B, MiniCPM-OCR + VL against MiniCPM-OCR + PaddleOCR): only Qwen3.5 2B helped on both sets; silent errors 46 → 41 (dev) and 35 → 31 (fresh).
- Median seconds per invoice, VL text alone (RTX Pro 6000): LFM3-VL 1.56 · Qwen3.5 1.92 · Granite 2.13 · WeVisOne 4B 3.82 · WeVisOne 2B 3.94 · Mage 20.16.

Every number said in the video is in `FACTS.json`.

## Limits

Both sets opened before (exploration) · one generic prompt ("Extract the text in the image."), not each model's own document prompt · only the Cowork build of Mage-VL · reader pipelines tuned on plain OCR text · VL extracting the four fields directly was not measured.

## Data

Real-document results use the DocILE benchmark (Šimsa et al., ICDAR 2023, arXiv:2302.05658) as an evaluation set only, under the research-access terms stated on the dataset page. No document, page image, OCR text or annotation from DocILE is redistributed; only aggregate scores are reported. The dataset organizers have been informed in writing of how the data is used, and published material will be updated in line with any guidance they provide.

## Files

| File | What it is |
|---|---|
| `FACTS.json` | Every number said in the video, as data |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and the Turkish source text |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
