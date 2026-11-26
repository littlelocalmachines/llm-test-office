# 1.1.2.1-1 — Custom test: Gemma 3 1B, part 1 of 2 · English transcript

Text in the order it was voiced. 135 lines. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[PARAGRAPH:kanca]
On the clean invoices we generated ourselves, all two hundred out of two hundred come out complete.
Move to real scanned invoices, and the exact same setup drops to forty-six out of three hundred.
And we did no fine-tuning at all on this one-billion-parameter Gemma three model running on our own computer.
Only the paper changed, and the result fell apart.
Even more surprising, the small model is not doing most of the heavy lifting here, and even promising development results drop sharply on unseen real invoices.
So how much can you really get out of this small one-billion-parameter model for invoice extraction without fine-tuning?

[PARAGRAPH:hukum_ozet]
Let's start with the direct numbers: on real scanned invoices, the verifying software alone gets ten out of three hundred right.
Connect it to the model, and it gains thirty-six invoices while breaking zero.
We kept our scope fixed from the start: one billion parameters, no fine-tuning, running locally to see how far this model goes.
On our own synthetic invoices and multi-template synthetic layouts, the model and software together reach a high peak and stay there comfortably.
On real scanned invoices, the picture changed completely.
Most of the gain still comes from the software.
At the start, we expected our tough synthetic invoices to represent real office documents well enough.
Instead, the results showed a deep gap between the synthetic world and real paper, because the messiness of real documents does not look like rule-based generators.
So how do we separate the model's share from the software's share without mixing them up?

[PARAGRAPH:yontem_kollar]
Giving the same invoice to the model alone produced one result, while pairing it with software produced something completely different.
We split the measurement into three tracks from the beginning.
The first track is just the model's answer, and the second track adds software that checks that answer against the document.
In the third track, we measured the software all by itself.
To count as correct under strict scoring, every requested field has to be complete and exact in a single valid data structure.
If a single character is off, the invoice gets zero.
In this first part, we never changed the tool reading the invoice; we used the ready-made text from the archive to test only the model and the verifying software.

[PARAGRAPH:kurallar_sinav]
Overfitting to development invoices is a major trap.
To prevent that, we set aside a separate test set for every level right from the start.
We freeze the code and acceptance criteria before the run, then run the sealed test just once on unseen real and synthetic invoices.
We expected this separation to slow us down, yet protect the truth.
Indeed, that one-shot sealed wall became our strongest safeguard against fooling ourselves throughout the work.
So what does the software actually do on synthetic invoices?

[PARAGRAPH:yapay_temel]
Without examples, the model scored zero under strict scoring.
Because even when it got the fields right, it wrapped them inside code fences.
Putting two example exchanges in front and placing the document before the instruction removed that formatting barrier.
Once we added the verifying software that checks the answer against the document, all two hundred out of two hundred clean invoices in the sealed test came out complete and exact.
On noisy text, one hundred ninety-seven invoices pass.
On trap invoices with heavy noise, the score is one hundred eighty.
The key distinction here is clear.
That huge jump under heavy noise does not come from the model itself, but from input software that cleans up confused letters and digits before the text ever reaches the model.

[PARAGRAPH:karma_ve_sablon]
The division of labor shows up most starkly on mixed invoices with forwarded emails, quotes, and multiple tax lines.
On the sealed test, the model alone got only six out of two hundred.
Add the software, and the score jumps from six to one hundred eighty-seven.
The model can easily read the invoice number and seller on these documents, but it never manages to add up multiple tax lines into a single total.
The software calculated the tax field almost every time.
On the fifty-template synthetic set, this pairing reaches eighty-six percent on the sealed test.
Across all synthetic levels, we tested prompt formats, example counts, schema constraints, and new cleanup ideas one by one.
The final attempts brought no gains; we ran out of ideas at these levels.

[PARAGRAPH:tam_okuma]
In full extraction, where we pull out every line item, the model alone almost completely collapses.
Even our first version of the software fell behind the software-only baseline.
Inspecting the errors one by one made it clear that mixing product codes into descriptions was not unique to Gemma three.
The problem comes straight from the table structure.
Shared document software that works across two different models lifts clean full extraction to one hundred sixty invoices.
When we add row-filtering layers tailored to Gemma three on top of that, we reach one hundred seventy-four invoices on the sealed test.
Not a single correct invoice was broken.
Still, when the text is degraded with heavy noise, even this shared software cannot bring full extraction up to a level suitable for daily use.
We had expected the small model to handle a clean line-item table with ease.
Instead, getting every single item right on one invoice gets exponentially harder, and the shared document software carries the main load again.
So how spotless was our own measurement setup?

[PARAGRAPH:olcu_kusurlari]
Before moving to real invoices, let's put our own mistakes on the table: some results from our first measurement pass were wrong because of our own measurement flaws.
An independent review uncovered serious leaks.
First, two real-invoice files we thought were separate test sets were pulling the same documents in order, so the entire smaller set sat inside the larger one.
Second, on the fifty-template synthetic invoices, the examples we gave the model had been picked from the hidden test set.
On top of that, our loader was feeding the model leftover template text that was not even printed on the page.
The data contradictions we blamed were our own fault.

[PARAGRAPH:kusur_duzeltme]
The software's input cleanup had also leaked into the model-only column.
On trap invoices with heavy noise, the pure model scored eighty out of two hundred.
With cleanup mixed in, it looked like one hundred seventy.
Layers from another model had also slipped onto the scorecard, and small tweaks of the same idea were counted as separate experiments.
One preregistered test failed right in front of us because of an escape-character bug in the old verifying software.
We retract all the old verdicts and strictly separate the splits by document, layout, and seller.
We wrote automated tests to stop these flaws from coming back and reran every measurement from scratch.
We had trusted that our measurement setup was solid from the start.
It turned out we could not see our own blind spots without an outside reviewer, and this cleanup makes every remaining number trustworthy.
With this clean ruler, what do real invoices show us?

[PARAGRAPH:gercek_hatalar]
Move to a public-archive set of real invoices with marked answers, and the picture suddenly gets much harsher.
During development, we tried fifteen idea families.
Thirteen of them brought no gain, and two of them—asking field by field and a letterhead rule—actually made the score worse.
Only two ideas work: reordering words by their row and column positions on the page, and listing software-found candidates for the model to choose from.
Combining the two brought us to twenty-four point five percent on the development set.
So where does the remaining three-quarters loss come from?
A three-tier measurement gave a striking breakdown.
Character-reading errors in the ready-made text account for roughly ten percentage points of the total loss on their own.
Broken page layout left a mark of only two to four points.

[PARAGRAPH:gercek_darbogaz]
In other words, even if page layout and text reading were spotless, two-thirds of the real invoices in the development set would still come out wrong.
The real problem is failing to pick the right candidate.
The model often grabs the due date or order date instead of the invoice date.
And the biggest bottleneck is the seller name.
Field definitions, schema constraints, similar examples, and feedback loops tried during development never got past that seller-name barrier.
We had expected almost all of this drop to come from bad scans.
Instead, the evidence shows the small model struggles to tell which piece of information belongs to whom in a complex real layout.
So does that twenty-four point five percent result hold up on unseen invoices?

[PARAGRAPH:muhurlu_cokusu]
Here is where the real surprise opened up.
On the development set, our best pipeline sat at twenty-four point five percent.
On the sealed test, that score dropped to fifteen point three percent.
On this test of three hundred real invoices, our preregistered criterion failed.
Splitting the test in two makes the reason clear.
On invoices whose layout we had seen during development, the score stayed in line at thirty-two out of one hundred fifty.
But on new invoices where we had seen neither the layout nor the seller before, the score falls to fourteen out of one hundred fifty.
That is only nine percent.
That means the gains from our real-invoice verifying software had quietly adapted to familiar layouts and did not carry over to a new invoice.

[PARAGRAPH:muhurlu_katki]
Even so, we need to record the model's own contribution accurately.
On the sealed test, software alone got only ten invoices right.
Adding the model lifted the total to forty-six without breaking a single correct invoice.
Looking field by field, date and total amount stay relatively high, while seller name remains the weakest link of the four fields.
We had predicted the drop on unseen layouts would be at most ten points.
The actual gap reached twelve points.
Because the combined strength of a small model and rule-based software unravels quickly on an unfamiliar invoice layout.
So can an uncertainty gate that catches bad invoices for a human, or higher-precision weight files, save the situation?

[PARAGRAPH:suphe_kapisi]
Under a second preregistration, we built an uncertainty gate to catch errors, but in practice the result was negative.
In this setup, a human still has to see every invoice.
When the gate sets aside invoices with weak or conflicting evidence, accuracy on the invoices that pass rises to thirty-six point seven percent.
Yet ninety percent of the invoices go to human review.
And almost two-thirds of the tiny slice that passes automatically is still wrong.
On unseen layouts, accuracy on invoices passing the gate stays at eighteen percent.
The uncertainty gate does not open a safe path.

[PARAGRAPH:agirlik_ve_guncel]
To see if less compressed, higher-precision weight files would lift the score, we compared five different weight versions on the same documents.
From the smallest file up to the full-precision version, no weight made a meaningful difference in the software-backed pipeline.
The smallest file is already enough.
As a final side check, we tried seven recent, multi-page broadcast invoices.
We did not get a single one right.
The striking part is this: on five out of the seven invoices, the model ignores the long document and simply copies the answer from the example invoice in the prompt.
We had expected at least higher-precision weights or an uncertainty gate to give us some breathing room on real documents.
The result showed the problem does not come from compression loss.
So putting all these findings together, under what conditions is this model usable, and where exactly does our boundary stand?

[PARAGRAPH:sinir_beyani]
The picture from all these tests does not fit into one blanket verdict, because the boundary splits sharply by task type and language.
Our software pipeline was built only for English invoices in US dollars using a dot as the decimal separator.
On a Turkish or European-formatted invoice, this pipeline does not work and the model is left on its own.
We never tried fine-tuning, and we kept the text reader fixed.
After testing fifteen idea families and running the sealed test once with a frozen pipeline, we are not claiming an absolute limit; with the evidence in hand, we say: with these methods, this far.
We had hoped a small model backed by rules would come close to a usable threshold on real invoices.
The result drew a line that is strong on synthetic invoices and unsafe on unfamiliar real ones.
We pushed the software as far as it goes; so what is the next concrete question on real invoices?

[PARAGRAPH:kapanis_kopru]
The clearest engineering lesson from this long run is this: perfect scores on synthetic tests and gains in development guarantee nothing on an unseen real invoice.
In part one, we did not change the model or fine-tune it; we pushed the software and prompts as far as they would go using the ready-made text.
On real invoices, we stopped at fifteen point three percent.
Yet our own measurement shows that roughly ten points of the error come straight from the text-reading stage.
So is the real problem in the reading?
In part two, we face the same invoices, leave the model alone, and change the local text and vision-language readers to see where they take the score.
