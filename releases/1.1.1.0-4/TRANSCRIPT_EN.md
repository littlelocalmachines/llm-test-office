# 1.1.1.0-4 — Interim video: MiniCPM-V 4.7 1B vs OCR · English transcript

Text in the order it was voiced. 80 lines. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[PARAGRAPH:kanca]
A small AI cannot look at an invoice image and pull out the details on its own.
First, something has to turn that image into text.
We gave that job to three different tools and ran them on the same two hundred sixty-one invoices.
The number of completely correct invoices ranged from forty-three to sixty-six.
So your choice of tool to turn the invoice into text shapes the result right from the start.
Which tool works better, and which one should you pick for your own work?

[PARAGRAPH:yontem_iki_adim]
Pulling details from an invoice takes two steps.
In step one, a tool turns the invoice image into plain text.
In step two, a small language model pulls out the invoice number, date, total amount, and vendor name from that text.
We kept step two fixed and only swapped out the tool in step one.

[PARAGRAPH:uc_arac]
Three tools competed for step one.
The first is the archive's ready-made text, which already comes with the invoice.
The second is an OCR model, a model built only to read text.
The third is a vision reading model, a model that tries to understand the image as a whole.
The vision reading model we are testing here is MiniCPM-V four point seven.

[PARAGRAPH:skor]
Here is the score in one table.
With the archive's ready-made text, the small model got forty-three invoices right.
With text from the vision reading model, that number rises to fifty-nine.
With text from the OCR model, it reaches sixty-six.
On the second set of two hundred invoices, the ranking stays the same.
In short, the vision reading model beats the archive's ready-made text, but falls behind the OCR model.

[PARAGRAPH:ders_ocr]
Here is the first lesson: if you need to pull text from invoices, start with an OCR model.
The vision reading model did not meaningfully beat the OCR model in any comparison.
In one comparison, the OCR model is clearly ahead.
On the second set, the gap narrows to one invoice, yet the direction stays the same.
We think the reason may be that an OCR model is built only to read text, while a vision reading model tries to understand the whole image.
We did not measure this.

[PARAGRAPH:ders_ayar]
If you do use a vision reading model, its setting matters.
This model compresses the image while reading it.
The default setting compresses the image sixteen times, while the light-compression setting compresses it only four times.
The light-compression setting finished ahead in four out of six comparisons.
It tied in the remaining two and never fell behind.
Its file is also smaller, and it cut off fewer pages midway: fourteen compared to twenty-one.

[PARAGRAPH:ders_ayar_neden]
We can see the difference directly on a single invoice.
The light-compression setting read the phone number's area code in full.
The default setting dropped the first digit.
That is just one example, not a general rule.
We think light compression preserves small digits and letters better.
The practical lesson is simple: do not accept the default setting as is, and test both settings on your own documents.

[PARAGRAPH:ikinci_kontrol_nedir]
The most dangerous mistake is an invoice that is wrong, but looks right.
We call this a hidden error.
To catch hidden errors, we built a second check.
We had the small model read the same invoice separately from two different texts.
When the two answers disagree, the invoice goes to a person.

[PARAGRAPH:ikinci_kontrol_sonuc]
Here is something unexpected.
The default setting, which lagged behind on its own, works better as a second check.
In five out of six comparisons, it left fewer hidden errors.
On the main set, hidden errors drop from forty-six to thirty-five.
That comes at a cost: invoices sent to a person rose from one hundred seventy-nine to one hundred ninety-three.
That is nearly three quarters of all the invoices.
We think the default setting produces more differing answers, so it sends more invoices to a person and reduces hidden errors that way.

[PARAGRAPH:ikinci_kontrol_ders]
This result did not hold everywhere.
On the second set, the same check pushed hidden errors up from twenty-one to thirty-four.
Here is the lesson: use a second check only where a hidden error costs you more than human review.
Where mistakes are not costly, sending most of your invoices to a person is an unnecessary burden.

[PARAGRAPH:modele_gore]
We tested all of this with three different small models.
The gain is meaningful only with Gemma.
With Llama and Qwen, the vision reading model makes no meaningful difference over the archive's ready-made text.
We saw something else too: while the vision reading model fixes some invoices, it breaks others.
With Llama, it fixed thirty invoices and broke twenty-seven.
The lesson: before carrying a result over to your own model, test it on your own model.

[PARAGRAPH:buyuk_modeller]
We also compared it against two larger vision reading models.
On the second set, MiniCPM-V beats both of them.
On the main set, it falls behind both.
So size alone tells you nothing.
Pick a model for how it performs on your own invoices, not because it is large or small.

[PARAGRAPH:bedeli]
Running this workflow has a low cost.
Together, the vision reading model and the small model take up about three gigabytes.
On a server graphics card, it took about two point three seconds per document.
That speed was not measured on an office computer.

[PARAGRAPH:sinirlar]
These results are not a final verdict; they are a first finding.
Both sets of invoices had already been opened in earlier tests.
We only told the vision reading model to extract the text, and we did not try its own recommended prompts.
Gemma also started low with the archive's ready-made text, so part of the gain may simply come from that low starting point.

[PARAGRAPH:kapanis]
Based on these measurements, here is the order to test on your own invoices.
First, put an OCR model in place.
If you use a vision reading model, start with the light-compression setting.
If a hidden error is costly, add a second check and budget for the work going to a person.
We measured how much Gemma can achieve with these tools in the second part of this special test.
For your invoices, which costs you more: a hidden error, or sending work to a person?
