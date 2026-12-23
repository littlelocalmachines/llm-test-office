# 1.1.2.2 — Custom test: MiniCPM5 1B · English transcript

Text in the order it was voiced. 89 lines. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[PARAGRAPH:kanca]
MiniCPM five is tiny, yet with our checking software it reads clean invoices almost without a mistake.
It got one hundred ninety-five of two hundred completely right.
Then we gave the same small model three hundred real scans it had never seen.
Alone, it got twenty-three.
So we built help around it: checking software, and several tools that turn a page into text.
It climbed to one hundred seven.
The model itself never changed.
What made the difference on the hard pile?

[PARAGRAPH:sonuc_temiz]
Start with the easy pile, the clean e-invoices that arrive as digital text.
Completely right means four details match: the number, the date, the total, and the seller.
The model alone managed that on one hundred eighty-six of two hundred.
Our software caught a few more mistakes and brought it to one hundred ninety-five.
Here it can do the job, as long as you spot-check.

[PARAGRAPH:sonuc_gercek]
Real scans are a different story.
Our best approach got one hundred seven of three hundred completely right.
That is about thirty-six percent.
The other one hundred ninety-three still had at least one wrong detail.
So on scans, treat it as an assistant that fills in a draft.
You check every invoice.

[PARAGRAPH:sonuc_kopru]
That leaves two lessons.
Do not judge a small model by its first answer, and do not leave it alone with scans.
But why does the same model do so well on one pile and struggle on the other?

[PARAGRAPH:neden_metin]
The model never sees the page; it only gets text.
On a clean e-invoice, that text is already perfect.
On a scan, another tool has to read the image first, and its mistakes are passed on.
Damaged letters are only part of the story, though.
When we added simulated scanner damage to invoices we generated, our software still brought the model to one hundred ninety-one of two hundred.
Real pages are harder, with crowded layouts and text in a jumbled order.

[PARAGRAPH:neden_alan]
So which detail goes wrong?
We checked the scans using ready-made text, the text that came with the scanned archive.
Dates were the easy part: the model got two hundred forty-seven of two hundred eighty-nine right.
Sellers were the weak spot, with only seventy-seven of two hundred twenty-one.
A page often names several companies, and the model has to pick one.
In an early finding on practice invoices, the right name was usually on the list we offered, and the model chose another.
So if you check only one thing, check the seller name.

[PARAGRAPH:adim_yazilim]
The first step was our software.
It lists the possible dates, amounts, and names it finds in the text.
The model picks from that list, and the software checks the pick against the text.
That took the score from twenty-three to seventy.
Neither works alone.
In an earlier sealed test, the software without the model got one of three hundred.

[PARAGRAPH:adim_okuyucu]
The second step was a better reader, the tool that turns the page image into text.
We tried twelve readings on practice invoices and kept the best one.
It looks at the page enlarged to three times its size.
With it, the score went from seventy to eighty-nine.
A better reader is a good first upgrade, but it is still not enough.

[PARAGRAPH:adim_oylama]
The third step answers our opening question.
We stopped looking for one perfect reader and used nine readings of the same page.
The model answers once for each reading, and for every detail the majority wins.
That is how we reached one hundred seven.
Compared with ready-made text, it fixed forty-five invoices and broke eight.
Different readers make different mistakes, so their agreement is worth more than one good reader.
The price is nine times the work.

[PARAGRAPH:sinir_plato]
We kept adding ideas until they stopped helping, this time on two hundred sixty-one practice invoices.
There the nine-reading vote scored one hundred six.
With eleven readings, it slipped to ninety-nine.
Special software for seller names did not help, and neither did asking the model again about the details where the readings disagreed.
No real gain, so we stopped.

[PARAGRAPH:sinir_tavan]
Then we asked a harder question: what if the reading were perfect?
We gave the model text corrected by people, and it got ninety-seven of three hundred.
Our nine-reading vote did better than that single perfect reading.
We think the model slips now and then even on perfect text, and the vote covers those slips.
There is still room above us.
For one hundred ninety-five invoices, every right detail appeared somewhere in the answers.
A perfect chooser could reach that.
With these methods, we got this far.
Fine-tuning is the next lever, and we have not tried it yet.

[PARAGRAPH:nerede_evet]
So where would we use it?
Digital invoices are a good fit, even when every supplier uses a different template.
Across many templates, the model alone got one hundred twenty-nine of one hundred thirty-five.
We also asked for the whole clean invoice, with every line item.
With our software, one hundred eighty of two hundred came back fully right, which is useful with checks.

[PARAGRAPH:nerede_hayir]
Do not let it work alone on any scan.
Be careful with cluttered pages too, where extra dates and amounts compete with the right ones.
On our hardest generated pages, it reached one hundred forty-nine of two hundred, even with the software.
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
These were English invoices in US dollars, one model, and no fine-tuning.
We knew the common scan mistakes from earlier work when we built the software.
And we did not measure how long the full vote takes.

[PARAGRAPH:kapanis]
If your invoices are digital, try it this week on twenty of your own.
If they are scans, let it write the draft, and keep the signature for yourself.
Which detail on your invoices goes wrong most often?
