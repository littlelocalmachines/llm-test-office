# Release 1.1.2.1-1 — custom test: Gemma 3 1B, part 1 of 2 (model and software)

Video: [youtu.be/cAipizoqJAM](https://youtu.be/cAipizoqJAM)

How far does a one-billion-parameter model go on invoice extraction, without fine-tuning? Gemma 3 1B (Google), running locally with llama.cpp. Three arms on every invoice: the model alone, the model with verifying software, and the software alone. Part 2 changes the reader (OCR and vision-language models).

**Finding:** 200 of 200 on our synthetic invoices; on 300 real scanned invoices it had never seen, the same frozen pipeline got 46 right, and on new layouts and sellers 14 of 150. The software alone found 10 of 300 real invoices; adding the model gained 36 and broke none. On real scanned invoices a human still checks every invoice. The sealed test was pre-registered before the run (`PREREGISTRATION_SEALED_TEST.sha256` is the SHA-256 of that document, which contains internal names and is not published); development-set accuracy 24.5% fell to 15.3% on the sealed test.

Before the real test the video shows our own measurement mistakes, found by an independent reviewer, and what we fixed. Five weight files of the model (QAT Q4_0, Q4_0, Q4_K_M, Q8_0, F16) gave no difference that passed the paired test. Every number said in the video is in `FACTS.json`.

## Data

Synthetic invoices come from our own generator (see [1.1.1.1](../1.1.1.1/)) and from FATURA (Limam et al., 2023, arXiv:2311.11856; data: Zenodo record 8261508, CC BY 4.0). Development measurements on real documents also drew on RVL-CDIP (Harley, Ufkes and Derpanis, ICDAR 2015) and Kleister (Stanisławek et al., 2021, arXiv:2105.05796); no document from either is redistributed. Real-document results use the DocILE benchmark (Šimsa et al., ICDAR 2023, arXiv:2302.05658) as an evaluation set only, under the research-access terms stated on the dataset page. No document, page image, OCR text or annotation from DocILE is redistributed; only aggregate scores are reported. The dataset organizers have been informed in writing of how the data is used, and published material will be updated in line with any guidance they provide.

## Files

| File | What it is |
|---|---|
| `FACTS.json` | Every number said in the video, as data |
| `MODEL_ARCHIVE.json` | The five Gemma 3 1B weight files: SHA-256 (equal to the Hugging Face LFS id) and repository commit |
| `PREREGISTRATION_SEALED_TEST.sha256` | SHA-256 of the sealed-test pre-registration, written before the run |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and the Turkish source text |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
