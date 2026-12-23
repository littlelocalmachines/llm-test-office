# 1.1.2.1-2 — Custom test: Gemma 3 1B, part 2 of 2 · English transcript

Text in the order it was voiced. 155 lines. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[PARAGRAPH:kanca]
A small model with one billion parameters, already old by today's standards.
On real scanned invoices, with no extra software, it gets only nine percent right.
We paired this model with helper software and a good reader.
On the sealed test, that rate rises to thirty-six percent.
With further exploration, it reaches forty-four point seven percent.
And we never touched the model itself.
So where did that jump come from, and which parts actually help your work?

[PARAGRAPH:yontem_iki_adim]
Pulling information out of an invoice takes two steps.
In the first step, a tool turns the invoice image into plain text.
We call that tool a reader.
In the second step, Gemma pulls four fields from that text: the invoice number, the date, the total amount, and the seller's name.
Gemma is a small member of Google's open model family.
It ran on our own computer, and we never retrained it.
Everything we changed sits around the model.

[PARAGRAPH:yontem_sinav]
For our measurements, we used three hundred real, unseen invoices.
Most of them are scanned paper sheets from old archives.
The rules were written and locked before the run, so they cannot be changed after seeing the results.
An invoice counts as right only when all four fields are right.
That is a strict bar.
An answer that gets the date right and the seller wrong scores zero.

[PARAGRAPH:basamak_tek_basina]
The first step on the ladder is Gemma on its own.
We gave Gemma the archive's ready-made text that came with each invoice, with no software alongside it.
Twenty-seven invoices came out right, which is nine percent.
That number was not in our pre-registration.
We recounted the saved answers with the software turned off.
The starting point is low, though that is no surprise for a model with one billion parameters.
The real question is how high we can push that number.

[PARAGRAPH:basamak_duzeltme]
The first piece of support is a correction layer.
It takes Gemma's answer and puts the date and total amount into one standard format.
Then it checks the answer against the text on the invoice and fixes any clear mismatch.
On its own, this software cannot read a single invoice.
Yet once it tidies up Gemma's answers, correct invoices climb from twenty-seven to forty-four.
The lesson is simple: instead of using a small model's raw answer as-is, put a correction layer right behind it.

[PARAGRAPH:basamak_aday_listesi]
The second support is smarter.
Software scans the invoice ahead of time and builds a candidate list of possible values for each field.
For example, every date and every amount printed on the page.
Instead of telling Gemma to find the answer, we tell it to pick from that list.
Together with a correction layer, correct invoices rose to sixty-five.
That is an official result on the sealed test.
The lesson here: give a small model options instead of an open-ended question.
Picking is easier than searching.

[PARAGRAPH:basamak_okuyucu]
The biggest jump came from the reader.
The archive's ready-made text was extracted a few years ago with a different tool.
Instead, we read the invoice image all over again.
As our reader, we chose an OCR model called MiniCPM-OCR.
An OCR model is a small model trained purely to read text.
It runs right on our own computer.
With the same Gemma and the same software, correct invoices jumped from sixty-five to one hundred and eight.
Fifty-one invoices got fixed, while only eight got worse.
That is the strongest gain on the sealed test.

[PARAGRAPH:okuyucu_neden]
We did not pick this reader at random.
We tested fifteen readers head-to-head on our development invoices.
The lineup included OCR models built purely to read text, as well as vision models that try to understand the whole image.
The OCR model won.
On the sealed test, the ranking stays the same.
A general-purpose vision model stops at ninety-five right.
Feeding in the text from both readers together stopped at one hundred and two, falling short of the single reader.
Our best guess is that for invoices, the real job is reading the text accurately, not interpreting the image.
We did not test that hypothesis separately.

[PARAGRAPH:iki_kaldirac]
Now let's put the two supports side by side.
A good reader alone, with no software, lifts twenty-seven to fifty-four.
Software alone, on the archive's ready-made text, lifts twenty-seven to sixty-five.
Together, they reach one hundred and eight.
So the two levers do not replace each other; they stack on top of each other.
The lesson: pick a good reader first, then narrow down the model's answers with software.

[PARAGRAPH:azami_arama]
The next two steps are an early finding, not a final verdict.
That is because the rules for this search were not locked in advance.
First, we ran five different readers separately.
For each field, we took the majority answer, like a panel taking a vote.
That pushed correct invoices up to one hundred and twenty-nine.
That is twenty-one more than a single reader.
There is a catch, though: running five readers means five times the work.

[PARAGRAPH:satici_yazilim]
The last step is software we wrote specifically for the seller's name.
When we looked at the errors, we saw we were stumbling most on the seller's name.
Two parts of that software worked.
The first filters out answers that are not names, like boilerplate lines such as "please return with payment" or street addresses.
The second completes a cut-off name using the full line on the invoice.
On fresh, never-used invoices, correct ones climbed from seventy-one to seventy-nine.
On the sealed invoices, one hundred and twenty-nine moved up to one hundred and thirty-four.
That final nudge is small and not statistically significant, though it points in the right direction.

[PARAGRAPH:merdiven_ozet]
Let's look at the whole ladder together.
Gemma alone started at nine percent.
We added a correction layer, a candidate list, a good reader, voting, and seller software.
With these methods, the rate got this far: forty-four point seven percent.
Two jumps stand out above the rest: a candidate list and an OCR model.
Both sit outside the model.
With the right support, a model this small gets all four fields right on nearly half of these real, old invoices.
This ladder is the clearest way to see what small models can do.

[PARAGRAPH:hata_alanlari]
So where do the remaining invoices fall short?
We looked at each of the four fields on its own.
The date is almost always right, at ninety-one point seven percent.
The invoice number and total amount sit around eighty-two percent.
The seller's name, however, stalls at forty-eight point four percent.
On most wrong invoices, only one field is off, and that field is usually the seller's name.
An invoice lists several organizations: the seller, the customer, an agency in between, and the payment address.
Gemma struggles to tell which one of them is the seller.

[PARAGRAPH:okuma_mi_karar_mi]
We tested whether this was a reading mistake.
On those same three hundred invoices, we swapped the labeled regions with human-verified text.
In other words, we made the reading spotless.
This too is an early finding, not a final verdict.
Even with spotless letters, the seller's name sits at forty-seven point five percent.
So the problem is not reading; it is deciding.
The lesson: if the seller's name matters to you, reserve that field for human review.
In our view, the next lever is teaching the model how to make that call through fine-tuning.
We have not tried that yet.

[PARAGRAPH:iki_okuyucu_denetim]
One more practical tip.
A wrong invoice usually looks just like a right one.
With a single reader, none of the one hundred and ninety-two wrong invoices gave themselves away.
The fix is simple: use two different readers.
Whenever their answers disagree, send that invoice to a human.
In this setup, unnoticed errors drop to forty-four.
The trade-off is that sixty-one point seven percent of invoices go to a human.
In a job where mistakes are costly, that trade-off is worth it.

[PARAGRAPH:kullanim_karari]
So where should you use this model?
On clean, digital e-invoices we generated ourselves, Gemma got two hundred out of two hundred right.
In that setting, it handles the job comfortably.
On old scanned invoices, though, it should not be left on its own.
There, it works as a fast assistant checked by a human.
That does not mean Gemma is a bad model.
What it shows is that a small model, placed in the right job with the right support, can carry a real workload.

[PARAGRAPH:pratik_bedel]
If you run this on your own computer, the reader sets the cost in time.
On a graphics card, the OCR model read a page in under a second.
On a regular processor with no graphics card, the same page takes about eleven seconds.
Gemma's own part finishes in under a second either way.
One more note: the free built-in OCR in Windows fell behind even the archive's ready-made text.
These timings were measured on a server, not an office computer.

[PARAGRAPH:tutmayan_fikirler]
Not every idea worked.
Across both parts, we tried fifteen families of ideas.
Thirteen of them brought no gain on real invoices.
Asking for the fields one by one actually hurt the score.
Asking the same question five times and taking a majority vote does not change the result, yet it multiplies the cost by five.
Ruling out the organization on the payment line also hurt the score, because sometimes the real seller is printed right there.
And when we gave Gemma a list of options and asked for the seller separately, it picked the very first option most of the time.

[PARAGRAPH:yolda_takildik]
Our own setup tripped a few times too.
We had two table files with the exact same name.
With the wrong file, one result came out as zero, while the right file gave seventy-one.
One night, another job pushed our model out of memory, so we had to redo seventeen reads.
We also found two bugs in our scoring code and two numbers missing from our summary list.
Every one of them is fixed and now guarded by an automatic check.
The lesson is simple: never trust a number until you test the setup that produced it.

[PARAGRAPH:calisma_sinirlari]
Keep the limits of these results in mind as well.
All the invoices are in one language and one currency.
For the numbers we call an early finding, not a final verdict, the rules were not locked ahead of time.
We built the seller software on separate invoices.
Our pre-written selection rule did not pick it, so we took one extra look at the sealed invoices.
Those invoices had already been seen, so that extra look does not count as an independent test.
We did not measure the run time or memory needed to run all five readers.

[PARAGRAPH:kapanis_cikarim]
Let's recap the three lessons one more time.
One: give a small model options instead of an open question.
Two: a good reader brings the biggest jump.
Three: the remaining challenge is deciding, not reading.
Without touching the model itself, we ended up with about five times as many correct invoices.
The next lever is fine-tuning, and we have not tried it yet.
With one billion parameters, an ordinary computer, and good helper software, this is what you can do.
On your own invoices, which field causes the most trouble?
