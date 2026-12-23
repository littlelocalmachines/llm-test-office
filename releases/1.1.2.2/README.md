# Release 1.1.2.2 — custom test: MiniCPM5 1B

Video: scheduled for 25 December 2026 on the YouTube channel Little Local Machines.

Can a one-billion-parameter local model read invoices? MiniCPM5 1B, 8-bit GGUF file, no fine-tuning. An invoice counts only when all four fields that were asked (number, date, total, seller) are right.

**Finding:** on clean e-invoices, 195 of 200 with our checking software. On real scanned invoices, 23 of 300 alone and 107 of 300 when the software and a vote of nine readings surround the same model.

## Real scans: the ladder (300 invoices, sealed test, run once)

| Step | Right of 300 | Number | Date | Total | Seller |
|---|---|---|---|---|---|
| Model alone, ready-made text | 23 | 192/262 | 216/289 | 164/288 | 56/221 |
| + our software | 70 | 186/262 | 247/289 | 202/288 | 77/221 |
| + the reader chosen on practice invoices | 89 | 207/262 | 255/289 | 224/288 | 84/221 |
| + vote of nine readings | **107** | 213/262 | 268/289 | 224/288 | 99/221 |
| Human-corrected text, one reading | 97 | 188/262 | 256/289 | 227/288 | 112/221 |

- Primary comparison, locked before the run (software → vote): 45 fixed, 8 broken, McNemar p < 0.0001. Chosen reader → vote: 29 fixed, 11 broken, p = 0.0064. Software → chosen reader: 45 fixed, 26 broken, p = 0.0319.
- The reader was chosen on practice invoices, before the sealed test. In the sealed test another reader (LFM3-VL) scored higher on its own: 95. We report 89 because the choice was locked. All nine are in `FACTS.json`.
- "Model alone" is a recount of saved answers without the correction layer.
- On 200 further real scans, used as a check before the sealed test: 46 (ready-made text), 54 (chosen reader), 73 (vote).

## How far we pushed it

- Practice set of 261 real scans: 75 (software), 87 (best single reader), 106 (nine readings), 99 (eleven readings). Special software for the seller name ended at 105, asking the model a second time at 105. No reliable gain, so we stopped as the pre-registration required.
- In 195 of the 300 sealed invoices, every right value appeared somewhere among the nine readings' answers. The gap from 107 to 195 is a choosing problem. Fine-tuning has not been tried.

## Synthetic invoices (earlier sealed test, made by our generator)

| Set | Software alone | Model alone | With software |
|---|---|---|---|
| Clean e-invoices, 200 | 134 | 186 | 195 |
| Simulated scan damage, 200 | – | 135 | 191 |
| Extra dates and amounts plus damage, 200 | – | 84 | 149 |
| Whole invoice with every line, clean, 200 | – | 90 | 180 |
| Many templates, 135 | – | 129 | 130 |

## Limits

- English invoices in US dollars, one model, no fine-tuning.
- Common kinds of scan errors were known from earlier work when the software was built.
- The vote needs nine times the calls; its full running time was not measured.
- A small set of seven long broadcast invoices: 0 right.
- The sealed scans ran on a rented A100 instead of our own machine. The rule for this was locked first, and the two set-ups were compared on the practice set: 72 against 75 and 85 against 87, differences not significant.

## Data

Real-document results use the DocILE benchmark (Šimsa et al., ICDAR 2023, arXiv:2302.05658) as an evaluation set only, under the research-access terms stated on the dataset page. No document, page image, OCR text or annotation from DocILE is redistributed; only aggregate scores are reported. The dataset organizers have been informed in writing of how the data is used, and published material will be updated in line with any guidance they provide.

## Files

| File | What it is |
|---|---|
| `FACTS.json` | The measurements behind the video, as data |
| `PREREGISTRATION.sha256` | SHA-256 of the pre-registration and its addendum, written before the runs (the documents contain internal names and are not published) |
| `TRANSCRIPT_EN.md`, `TRANSCRIPT_TR.md` | Public transcripts: the voiced English text and its Turkish translation |
| `STERILIZATION.md` | Scan for personal or internal information |
| `MANIFEST.sha256`, `damga/`, `MANIFEST.sha256.sig` | Seal of this whole folder |
