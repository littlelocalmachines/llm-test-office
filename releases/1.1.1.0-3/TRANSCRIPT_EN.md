# 1.1.1.0-3 — Interim video: vision-language models vs OCR · English transcript

Text in the order it was voiced. 100 lines. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[PARAGRAPH:kanca]
We tested six vision-language models in eighteen pairings.
Not a single pairing beat ready-made OCR significantly on both of our invoice sets.
Our best model pulled the invoice values out as cleanly as PaddleOCR, yet when it came to picking the fields, the small reader could not turn that gain into a better result.
Stranger still, one model did not read the invoice at all; it decided it was an agent sitting at a computer and tried to copy the page with keyboard shortcuts.
So can a vision-language model that looks straight at the invoice replace OCR, or at least serve as a reliable second pair of eyes beside it?

[PARAGRAPH:hukum_tablo]
Our pre-registered decision rule was clear.
For a vision-language model to count as useful, the same reader had to beat its ready-made OCR result on both sets, with a chance probability below five percent.
None of the eighteen pairings passed that rule.
No model significantly beat MiniCPM OCR.
Qwen three point five and LFM three gave a single-set signal, only with Gemma three and only on the development set, lifting forty-three correct reads to sixty-four and sixty-three.
In contrast, the small WeVisOne and Mage pulled every reader down, significantly, on both sets.
We expected vision-language models to see the page layout directly and carry at least one reader upward.
But the table shows that the bottleneck is still the reader model, not the reading step.

[PARAGRAPH:nedir_kurulum]
A vision-language model, VL for short, cuts the page image into numeric pieces and feeds them straight into a language model.
In our setup, every model comes as two separate files: the language model and the image layer.
One invoice page at one hundred forty-four dots per inch turns into roughly one thousand nine hundred input tokens.
In the four setups of our custom tests, ready-made text was step one and OCR was step two.
This study builds step three, where VL replaces OCR, and step four, where VL becomes a second pair of eyes.
OCR recognizes characters without knowing what it is reading, while VL looks at the whole page and writes free text.
But that freedom also brings the risk of writing something that is not on the page, or falling into repetition.

[PARAGRAPH:yontem_modeller]
We tested six of the newest vision-language models on the two hundred sixty-one invoice development set and on the fresh set.
Every model got the same English text-dump prompt, at temperature zero, with a limit of four thousand ninety-six tokens.
The four fields were then extracted by three readers that had been weak in our common tests: Llama three point two, Gemma three and Qwen three.
We ran every model on Google Colab; for the readers and the LFM vision-language model, we also checked that the file was byte-for-byte identical to our local copy.
The back-end difference between our local machine and the cloud stayed at noise level; the same reader gave the same result in both places on the vast majority of invoices.
Rather than stacking method in front of the findings, we chose to summarize it here; all the details of the test rules are in our how-we-test video, linked in the description.

[PARAGRAPH:metin_kapsami]
When we looked only at the produced text, without calling any reader, an interesting picture emerged.
Qwen three point five carries the four correct values from the invoice into its text as well as PaddleOCR does.
On the development set, it carried all four fields into the text on two hundred twenty-three invoices.
On the fresh set, it carried all four values on one hundred seventy-three invoices.
PaddleOCR stopped at one hundred seventy-one invoices on the fresh set.
The LFM three vision-language model caught up with them as well, but only on the fresh set, with one hundred seventy invoices.
Granite Vision, with one hundred thirty-seven invoices, stayed at the level of ready-made OCR.
We had assumed two-billion-parameter vision-language models would trail OCR engines on scanned pages, but we saw that the best of them can match the best OCR engines in raw text extraction quality.

[PARAGRAPH:dokum_arizalari]
The real surprise we mentioned in the hook appeared when we opened the six hundred six raw page dumps.
Mage Cowork does not read the invoice; it believes it is an agent at a computer.
It made a plan: the document is open on the screen, so let me select the text and copy it.
It produced agent commands on forty-seven pages, and on more than half of them it tried to press control A or control C.
On top of that, even though we asked for thinking mode to be off, it mixed its inner reasoning into the dump on every page.
The WeVisOne models, meanwhile, tag every line with page coordinates and produce a position-coded dump.
The small version hit the token ceiling on two hundred ninety-two pages and fell into a loop.
We assumed a plain-text prompt would give plain text from all of them, but we saw that the format a model was trained on can override the prompt; now let us see how these dumps affect the readers.

[PARAGRAPH:okuyucu_zirve]
When we moved on to extracting the four fields from the text, the highest Llama result on the fresh set came from the Qwen three point five vision-language model.
It reads sixty-two of the two hundred invoices correctly.
Against the forty-nine correct reads of ready-made OCR, that rise looked promising.
But the chance probability stayed at six percent, so it did not clear the pre-registered five percent threshold.
It did not separate significantly from the fifty-three correct reads of MiniCPM OCR either.
With Gemma three, the gain that reached sixty-four correct on the development set stopped at thirty-eight on the fresh set.
That is back to the thirty-seven correct reads of ready-made OCR.
We had hoped the jump of twenty-one invoices on the development set would carry over to the fresh set, but here we confirmed once again how fragile the Gemma results are.

[PARAGRAPH:bicim_cokusu]
The finding that taught us the most is that carrying the correct values fully into the text is not enough for a small reader.
Qwen three point five carried the correct values into its text as cleanly as PaddleOCR.
Even so, the Qwen three reader read sixty-nine invoices correctly with PaddleOCR text on the fresh set, but only forty-nine with the vision-language text.
The heavier collapse happens with WeVisOne.
Its large version carried the correct values into the text on two hundred twenty invoices, yet because of the position codes written next to them, Gemma three read only five invoices correctly.
In the raw answers, we see Gemma writing the same foreign invoice number into most of the invoices.
We expected the reader score to rise as text quality rose; but our reader pipelines, tuned to plain text, were thrown off by the table and position tags of VL.
So can these models, which cannot beat OCR on their own, catch silent errors when they work as a second pair of eyes?

[PARAGRAPH:ikinci_goz_sonuc]
In the fourth setup, we had the same reader read each invoice twice.
The first reading comes from MiniCPM OCR text, the second from the vision-language model's text.
If the two answers disagree on even one field, we flag the invoice for human review.
If both make the same mistake, we count it as a silent error, the most dangerous case.
Against the baseline where two OCR engines work together, the only pairing that helped on both sets was Qwen three point five with Llama three point two.
On the development set, this pair cut silent errors from forty-six to forty-one.
On the fresh set, it also brought both the silent errors and the number of flagged invoices below the baseline.
There, silent errors fell from thirty-five to thirty-one.
The number of flagged invoices dropped to one hundred twenty-eight.
We expected that combining two different kinds of reading would catch more errors than combining two OCR engines, but that only held for Qwen three point five with Llama.

[PARAGRAPH:ikinci_goz_bedel]
For the other models, the drop in silent errors came at a heavy price.
For example, the small WeVisOne version cuts silent errors to twelve on the development set.
But to do that, it flagged two hundred twenty-nine of the two hundred sixty-one invoices, sending almost every invoice to a human.
With Mage, no text was dumped, so the two answers disagree on every invoice; silent errors went to zero, but every invoice landed on a human.
With the Gemma three and Qwen three readers, no vision-language model worked as a second pair of eyes.
We had hoped the second-eye setup would keep the human workload steady and only filter out silent errors.
But we saw that a weak second reading creates disagreement on every invoice and dumps all the work on a human; now let us look at the hardware and time cost of this one clean gain.

[PARAGRAPH:bedel_boyut_hiz]
Does putting a vision-language model in front of a small reader actually count as making the system bigger?
Our answer is yes, because the Llama three point two pipeline, one point three gigabytes on its own, grows to four gigabytes of files when Qwen three point five is added.
So the total parameter count of a one-billion-parameter reader pipeline roughly triples.
When we pair the large WeVisOne with the Qwen three reader, the total file size climbs to seven point seven gigabytes.
When we measured speed alone on the cloud graphics card, the median time per invoice for LFM three was one point five six seconds.
Qwen three point five reads an invoice in one point nine two seconds.
The small WeVisOne took a median of three point nine four seconds per invoice, and its loops dragged some pages out much longer.
Mage, because of its useless agent plans, spent a median of more than twenty seconds per invoice.
In the second-eye setup, the baseline already runs two OCR engines and a reader; the cost there is putting the two-billion-parameter Qwen three point five in place of PaddleOCR.
We think that is an expensive trade for a drop of four or five silent errors; so what are the limits of this measurement?

[PARAGRAPH:sinirlar]
Let us put the limits of this work plainly on the table.
Both invoice sets we used had already been opened in the earlier OCR study.
The Llama and Gemma pipelines were tuned on the development set, so every result here is exploration, not a verdict.
For a fair comparison, we gave all six vision-language models a single generic text-dump prompt.
We did not try the models' own document-reading prompts; WeVisOne's position codes and loops might change with a different prompt.
We also tested only the Cowork agent version of Mage, which is built to use a computer.
So our finding does not describe that model's general document-reading ability; it shows that this version, with this prompt, did not dump text.
Finally, we only had the vision-language models dump text; we have not yet measured them extracting the four fields directly, without a reader.
We record these limits not to soften the results, but to pin down exactly which question the next pre-registered experiment will answer.

[PARAGRAPH:kapanis]
The core engineering lesson from this exploration is clear.
The best small vision-language models can read the correct values on an invoice as well as classic OCR.
But more than any success claim on a model card, the format of its dump decides the small reader's fate.
Our natural next step is to tune the small reader's software pipeline to the vision-language model's table format, or to remove the reader and have the vision-language model extract the four fields directly.
Both of these need a new pre-registration.
So if you were building your own local document pipeline, would you put a vision-language model in front of your small reader and grow the system, or would you have the vision-language model extract the fields directly?
