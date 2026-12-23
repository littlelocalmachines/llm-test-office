# 1.1.2.2-LORA — Custom test: MiniCPM5 1B with LoRA training · English transcript

Text in the order it was voiced. 99 lines. This is the text that was voiced in the video.

[PARAGRAPH:kanca]
MiniCPM five is tiny, and on its own it is bad at real scanned invoices.
We gave it three hundred, and it got thirty-four completely right.
So we built help around it, and then we trained it.
The training took about six minutes, on two thousand invoices we made up.
The score climbed to one hundred sixty-four.
But the training also cost us something.
So when is it worth training a tiny model of your own?

[PARAGRAPH:sonuc_temiz]
Start with the easy pile, clean e-invoices that arrive as digital text, and the original model.
Completely right means four details match: the number, the date, the total, and the seller.
The model alone managed that on one hundred eighty-six of two hundred.
Our software caught a few more mistakes and brought it to one hundred ninety-five.
Here it can do the job, as long as you spot-check.

[PARAGRAPH:sonuc_gercek]
Real scans are a different story.
Our best approach, with training, got one hundred sixty-four of three hundred completely right.
That is about fifty-five percent.
The other one hundred thirty-six still had at least one wrong detail.
So on scans, treat it as an assistant that fills in a draft.
You check every invoice.

[PARAGRAPH:sonuc_kopru]
That leaves two lessons.
Do not judge a small model by its first answer, and do not leave it alone with scans.
But why is one pile so much harder than the other?

[PARAGRAPH:neden_metin]
The model never sees the page; it only gets text.
On a clean e-invoice, that text is already perfect.
On a scan, another tool has to read the image first, and its mistakes are passed on.
Damaged letters are only part of the story, though.
When we added simulated scanner damage to invoices we generated, our software still brought the model to one hundred ninety-one of two hundred.
Real pages are harder, with crowded layouts and text in a jumbled order.

[PARAGRAPH:neden_alan]
So which detail goes wrong?
We checked the scans before training, using ready-made text that came with the scanned archive.
Dates were the easy part: the model got two hundred fifty-seven of two hundred eighty-seven right.
Sellers were the weak spot, with only ninety-five of two hundred fifty-one.
A page often names several companies, and the model has to pick one.
In an early finding on practice invoices, the right name was usually on the list we offered, and the model chose another.
So if you check only one thing, check the seller name.

[PARAGRAPH:adim_yazilim]
The first step was our software.
It lists the possible dates, amounts, and names it finds in the text.
The model picks from that list, and the software checks the pick against the text.
That took the score from thirty-four to sixty-nine.
Neither works alone.
In an earlier sealed test, the software without the model got one of three hundred.

[PARAGRAPH:adim_okuyucu]
The second step was a better reader, the tool that turns the page image into text.
We tried twelve readings on practice invoices and kept the best one.
It looks at the page enlarged to three times its size.
With it, the score went from sixty-nine to ninety.
A better reader is a good first upgrade, but it is still not enough.

[PARAGRAPH:adim_oylama]
The third step was a vote.
We stopped looking for one perfect reader and used nine readings of the same page.
The model answers once for each reading, and for every detail the majority wins.
That is how we reached one hundred fourteen.
Compared with ready-made text, it fixed fifty-four invoices and broke nine.
Different readers make different mistakes, so their agreement is worth more than one good reader.
The price is nine times the work.

[PARAGRAPH:sinir_plato]
We kept adding ideas until they stopped helping, this time on two hundred sixty-one practice invoices.
There the nine-reading vote scored one hundred six.
With eleven readings, it slipped to ninety-nine.
Special software for seller names did not help, and neither did asking the model again about the details where the readings disagreed.
No real gain, so we stopped changing the help around the model.

[PARAGRAPH:lora_egitim]
That left the model itself.
We used LoRA, a light kind of training that adds a small set of corrections on top of the original model.
We wrote a program that makes up invoices, with the traps we had seen in practice.
Several company names on one page, old balances, and damaged letters.
Not one real invoice went into the training.
Two thousand made-up invoices were enough.
Eight thousand did no better in practice.

[PARAGRAPH:lora_sonuc]
Then came the sealed test, with the same three hundred scans for both versions.
The nine-reading vote went from one hundred fourteen to one hundred sixty-four.
Training fixed sixty-eight invoices and broke eighteen.
The seller name, our weak spot, improved the most, from one hundred twenty-three to one hundred sixty-five of two hundred fifty-one.
And one reading with the trained model got one hundred thirty-one.
That is about as good as nine readings without training.

[PARAGRAPH:lora_bedel]
But training had a price.
On two hundred fresh clean invoices, the original model with our software got one hundred ninety-eight right.
The trained one got one hundred eighty-nine.
Without the software, it fell from one hundred ninety-one to one hundred forty-eight.
Most of those mistakes were in the tax amount, and our training never asked about tax.
So keep both files: the trained model for scans, and the original for clean invoices.

[PARAGRAPH:nerede_evet]
So where would we use it?
Digital invoices are a good fit, even when every supplier uses a different template.
Across many templates, the original model alone got one hundred twenty-nine of one hundred thirty-five.
We also asked for the whole clean invoice, with every line item.
With our software, one hundred eighty of two hundred came back fully right, which is useful with checks.

[PARAGRAPH:nerede_hayir]
Do not let it work alone on any scan.
Be careful with cluttered pages too, where extra dates and amounts compete with the right ones.
On our hardest generated pages, the original model reached one hundred forty-nine of two hundred, even with the software.
And on a small sample of long broadcast invoices, it got none of the seven right.

[PARAGRAPH:nasil_basla]
If you want to try this at work, start with three habits.
First, if your invoice already contains digital text, use that text and skip the scan.
Second, for scans, run at least two different readers and send every disagreement to a person.
Third, look at the seller name before anything else.
One small tip: take the eight-bit model file.
The smallest file we tried dropped from seventy-five to sixty-five on practice invoices, an early finding.

[PARAGRAPH:sinirlar]
A few limits before you go.
These were English invoices in US dollars, and one model.
We knew the common scan mistakes from earlier work when we built the software and the training invoices.
On an earlier set of three hundred scans, the same vote without training got one hundred seven, so expect the numbers to move a little.
And we did not measure how long the full vote takes.

[PARAGRAPH:kapanis]
If your invoices are digital, try it this week on twenty of your own.
If they are scans, let it write the draft, and keep the signature for yourself.
Which detail on your invoices goes wrong most often?
