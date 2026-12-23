# Release 1.1.2.2-LORA — custom test: MiniCPM5 1B with LoRA training

Video: scheduled for 25 December 2026 on the YouTube channel Little Local Machines. This release holds the numbers and the transcript of that video. The earlier release `1.1.2.2` is the first round without training; it is sealed and stays as it was.

Is it worth training your own one-billion-parameter model to read invoices? An invoice counts only when all four fields that were asked (number, date, total, seller) are right.

**Finding:** training on 2,000 made-up invoices took our best method from 114 to 164 of 300 real scanned invoices. The price: on clean e-invoices the trained model fell from 198 to 189 of 200. We keep both files: the trained one for scans, the original for clean invoices.

## Real scans (300 new invoices, sealed test, run once)

| Set-up | Original | Trained | Fixed / broken | McNemar p |
|---|---|---|---|---|
| Model alone, ready-made text | 34 | **111** | 85 / 8 | < 0.0001 |
| + our software | 69 | **121** | 63 / 11 | < 0.0001 |
| + the reader chosen on practice invoices | 90 | **131** | 60 / 19 | < 0.0001 |
| + vote of nine readings (primary) | 114 | **164** | 68 / 18 | < 0.0001 |

- These 300 invoices share no document with the 300 of release `1.1.2.2`, where the untrained vote got 107. Expect the numbers to move a little between sets.
- One reading with the trained model (131) against nine readings with the original (114): 53 fixed, 36 broken, p = 0.0893. Not a certain difference, so we call them about as good as each other.
- Known layouts: 54 to 76 of 152. New layouts and sellers: 60 to 88 of 148.
- 136 of the 300 still have at least one wrong field after training.

Fields right of asked, vote of nine readings:

| Field | Original | Trained |
|---|---|---|
| Number | 219/268 | 246/268 |
| Date | 269/287 | 276/287 |
| Total | 241/291 | 247/291 |
| Seller | 123/251 | 165/251 |

## The price (200 new clean synthetic invoices)

| Set-up | Original | Trained |
|---|---|---|
| Model alone | 191 | 148 |
| With our software | 198 | 189 |

Most of the model-alone mistakes were in the tax field (38). The training never asked about tax.

## Training

- LoRA, rank 16, alpha 32, 2 epochs, 250 steps, learning rate 2e-4. 352 seconds on a rented A100 that was also running the readers. The layer was then merged and saved as an 8-bit GGUF file.
- Every training invoice was written by our generator. No real invoice, name or text went in; examples that shared a seller name or an eight-word run with the real set were removed (196 of 16,000).
- The kinds of trap in the training invoices (several company names, old balances, damaged letters) were known from the practice set. That is an advantage, and we say so.
- Practice set of 261 real scans, vote of nine: 106 without training, 138 with 500 examples, 149 with 2,000, 147 with 8,000. A larger layer (rank 64) got 137. We stopped there, as the pre-registration required.
- A check on 200 further real scans before the sealed test: 73 to 95.

## Limits

- English invoices in US dollars, one model, one training recipe, one training run for each data size.
- The original model was asked with two worked examples in the prompt, the trained model without them, each in the form it works with.
- The vote needs nine times the calls; its full running time was not measured.
- Training and sealed runs used a rented A100.
- The trained model file and the training invoices are not part of this release.

## Data

Real-document results use the DocILE benchmark (Šimsa et al., ICDAR 2023, arXiv:2302.05658) as an evaluation set only, under the research-access terms stated on the dataset page. It was not used for training. No document, page image, OCR text or annotation from DocILE is redistributed; only aggregate scores are reported. The dataset organizers have been informed in writing of how the data is used, and published material will be updated in line with any guidance they provide.

## Files

| File | What it is |
|---|---|
| `FACTS.json` | The measurements behind the video, as data |
| `PREREGISTRATION.sha256` | SHA-256 of the pre-registration and its addendum, written before the sealed test (the documents contain internal names and are not published) |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and its Turkish translation |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
