# 1.1.1.4 — Invoice common test, overall evaluation (11 models) · English transcript

One sentence per line. Voices: `[VOICE:HOOK]` hook, `[VOICE:NARRATOR]` narrator, `[VOICE:CLOSER]` closing. 188 sentences. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[VOICE:HOOK] [PARAGRAPH:kanca]
In our common test arena, we tested ten small models across three groups.
Then, in our interim video, we ran the LFM three model on the exact same two hundred invoices.
Now it is time to lay the report card of all eleven models on both clean and degraded text out on a single table.
In the easy test on clean text, five of the eleven models left pure software behind.
On the task of reading the entire invoice, however, only a single model was able to catch up with pure software.
So what changed when we degraded the invoices?
While pure software dropped to fifty-five correct reads, eight of our models rose above it.
Moreover, both ends of the speed and accuracy table are held by two models from the very same family.
In this overall evaluation video of our common test series, we place all eleven models side by side for the first time.
Let us see together which model shines where, which one gets stuck where, and how we will move forward in the custom tests.
Let's begin!

[VOICE:NARRATOR] [PARAGRAPH:turnusol]
For those arriving at our channel straight from a test video, perhaps after searching for a model name, let's state one thing up front: the common test works like litmus paper.
We give every model the same prompt, the same rules, and the same output format; our goal isn't to condemn a model, but to see where each model gets stuck and separate whether the cause is the model itself or the package we built around it.
That's why some low scores come not from a model's reading ability, but from the answer not being packaged in the format we expected; wherever we spot these, we mark them one by one.
Models that get stuck in the common test will be tested again in upcoming custom test videos, with our test engine tuned specifically for each model.

[PARAGRAPH:hesap]
First, let's recall the rules of this evaluation so we can read the results of all eleven models on the same scale.
Across three common test groups, we had tested ten models in total.
Four models competed in the first group, and three models each competed in the next two groups.
We also ran the LFM three model, released after the third group, through the exact same engine in our interim video.
That way, all eleven models saw the exact same two hundred synthetic invoices.
We gave all of them the same prompt and measured them across two tiers.
In the first tier, we ask for five basic pieces of information from the invoice: number, date, seller, tax, and total.
In the second tier, the entire invoice is requested along with all of its line items.

[PARAGRAPH:puan]
We use two different scoring systems.
The first is the strict system.
We require the correct answer in a specific format.
For an application built around a model to run without issues, models must adhere to that format requirement.
The second is the flexible system, where we check for accurate content without getting hung up on format requirements.
These two readings give us valuable insight into model capabilities and the software support a model requires.
On the other side of our comparison scale sits pure software, which runs on rules without using any model at all.
Pure software produced one hundred forty-two correct reads across two hundred clean invoices.
It stands at the exact same mark in both tiers.
On degraded invoices, however, it reached fifty-five correct reads in the easy test and only six in the hard test.

[PARAGRAPH:ortam]
Testing was carried out on our Asus ProArt computer while plugged in, with manual mode selected so all settings were kept at maximum.
The clean-text run across the three common test groups took roughly twelve hours in total.
Afterward, we ran the models again on the same noisy invoice set.
The LFM three model, released after the three groups, was also tested in the exact same environment on both clean and noisy invoices.
Between runs conducted on different days, we measured with a control experiment whether the power setting affected speed.
Because we confirmed there was no difference at all, we can directly compare the clean-text speed data of all eleven models side by side.

[VOICE:NARRATOR] [PARAGRAPH:genel_bakis]
We have eleven small models on our table.
From the first group come the smaller MiniCPM five model, Gemma three, Llama three point two, and SmolLM two.
In the second group are LFM two, LFM two point five, and Qwen three.
From the third group came the Qwen three point eight distillation model, the larger MiniCPM five model, and Qwen three point five.
The LFM three model that we tested in our interim video completes the table as the eleventh row.
Now let's open the report card of these eleven models step by step through our core questions.

[PARAGRAPH:temiz_kolay]
Our first question is this: who reads the five basic fields on a clean invoice?
The picture is clear.
In the easy test, five out of eleven models stood out.
They surpassed both the seventy percent threshold and the one hundred forty-two correct reads of pure software.
At the top of the list stands the larger MiniCPM five model with one hundred ninety-eight correct reads.
Right behind it comes Qwen three point five with one hundred ninety-two correct reads, and both reach the blue tier.
They are followed by LFM two point five with one hundred sixty-one correct reads and LFM three with one hundred fifty-six.
The fifth model to pass the threshold was the smaller MiniCPM five model with one hundred forty-seven correct reads.
Below pure software come SmolLM two with one hundred twenty-seven correct reads and Qwen three with ninety-nine.
While the LFM two model stops at seventy-seven correct reads, at the very bottom of the table we see three zeros.
The owners of these three zeros are Gemma three, the Qwen three point eight distillation model, and Llama three point two.

[PARAGRAPH:paketleme]
Our second question: do all three of these zeros say the same thing?
No, they do not.
When we place the strict score and the flexible score side by side, an instructive truth emerges.
All three zeros come not from the model, but from packaging or schema issues, so we do not say these models failed to read.
Under flexible scoring, the Gemma three model read one hundred forty invoices accurately, and the distillation model read one hundred twenty-five.
However, because both wrapped their answers inside code fences, they receive zero under strict scoring.
Llama three point two writes the field keys properly, but writes numbers as text and gets caught on the schema rule.
In the Qwen three model, there is a small packaging loss on eight invoices.
In the LFM three model, strict and flexible scores stay identical at one hundred fifty-six.
Thirty-six of the forty-four invoices it missed come not from packaging, but from writing the converted date into an extra field of its own.
These models that got caught on packaging and schema will be measured again in custom test videos with our engine tuned to them.

[PARAGRAPH:boyut_surum_egitim]
Our third question is brief: is size, version, or training the deciding factor?
When we look across all eleven models, the rank correlation between size and score gives only a weak hint.
Three controlled comparisons where we hold variables fixed one by one reveal the real picture.
First, looking at size, moving from the smaller to the larger model in the MiniCPM five family raises the score from one hundred forty-seven to one hundred ninety-eight.
Second, moving from the LFM two model to LFM two point five at the exact same size jumps the score from seventy-seven to one hundred sixty-one.
Third, looking at training, the one hundred ninety-two correct reads of Qwen three point five drop to zero under strict scoring in the distillation model trained on top of it.
Even under flexible scoring, where we set packaging aside, the distillation model's score drops to one hundred twenty-five.
The third version of the same family, LFM three, does not differ significantly from the previous version in the easy test at one hundred fifty-six correct reads.
In the hard test, however, it carries the score from twelve up to eighty-five.
Because the hard test comparison was added after seeing the results, we record this difference as a finding rather than a verdict.
Our conclusion sentence is clear: size helps, but version and training are at least as decisive as size.

[PARAGRAPH:temiz_zor]
Our fourth question: who can read the entire invoice along with all of its line items?
Here the exam gets tough.
When we move to the hard test, the table stiffens and only a single model passes the seventy percent threshold.
While the larger MiniCPM five model extracts one hundred fifty-one correct invoices, pure software extracts one hundred forty-two.
The difference between the two does not pass our statistical test; in other words, our best model and pure software are neck and neck.
Behind them, the Qwen three point five model reaches eighty-eight correct reads, and LFM three reaches eighty-five.
LFM two point five produced twelve correct reads, while Qwen three produced five.
The SmolLM two model stopped at four correct reads.
The other five models score zero.
So on the task of reading a clean invoice in full, our best model at this size is in the same territory as pure software.

[PARAGRAPH:taban_eslesme]
In our fifth question, we paired the invoices one by one against pure software for every model in the easy test.
The contrasts are striking.
We had five models that beat pure software; however, in only three of them does the difference pass our statistical test.
Those three models are the larger MiniCPM five model, Qwen three point five, and LFM two point five.
In the larger MiniCPM five model, there were fifty-eight invoices solved only by the model, compared with two solved only by software.
In Qwen three point five, that pairing is fifty-seven compared with seven invoices.
In the LFM two point five model, we see forty-four compared with twenty-five invoices.
By contrast, in the LFM three model and the smaller MiniCPM five model, the difference against pure software does not pass the statistical test.
The LFM three model stayed at a forty-nine to thirty-five pairing.
The smaller MiniCPM five model gave a forty-one to thirty-six pairing.

[VOICE:NARRATOR] [PARAGRAPH:gurultu_neden_ve_taban]
Now let's turn to the core question we have been chasing since our intro video: the noisy text test.
This is the real exam.
On invoices that pass through a scanner, zero and capital O, or five and the letter S, get mixed up with each other.
We degraded the exact same two hundred invoices by hiding information rather than destroying it, and fed them back to all eleven models and pure software.
Under noise, pure software drops from one hundred forty-two down to fifty-five in the easy test.
Pure software's loss was sixty-one percent.
The models' losses, by contrast, stay from twenty-five to thirty-eight percent.
In other words, noise inflicted damage on rule-based pure software roughly double that of the models.

[PARAGRAPH:gurultu_kolay]
In the noisy easy test, eight out of eleven models rise above pure software.
In five of the seven models where paired testing was run, that difference is statistically significant.
LFM three is also above pure software; however, because paired testing was not run on it, we do not call that difference significant.
Two models share the top spot under noise.
The Qwen three point five model produced one hundred forty-four correct reads, while the larger MiniCPM five model produced one hundred forty-three.
Both reach more than two and a half times the score of pure software.
They are followed by LFM two point five with one hundred three correct reads and LFM three with one hundred two.
The smaller MiniCPM five and SmolLM two produced ninety-one correct reads each.
Then come Qwen three with sixty-eight and LFM two with fifty-six correct reads, both above pure software.
Moreover, we saw a very clear pattern: noise pulled every model down, but left the ranking almost completely unchanged.

[PARAGRAPH:gurultu_paket_ve_zor]
For the models with a strict score of zero in the noisy easy test, the picture was the same as on clean text.
Under flexible scoring, the Gemma three model reached one hundred three and the distillation model reached ninety-eight correct reads, beating pure software by a wide margin.
When we moved to the noisy hard test, across the three common test groups only two models had managed to produce any correct reads.
The larger MiniCPM five model reads thirty-five invoices without error, and Qwen three point five reads thirty-one.
The LFM three model, run after the three common test groups, produced sixteen correct reads.
Pure software stays at only six correct reads in this tough exam.
That gave us three models in total able to produce correct reads in the noisy hard test.
The distillation model ran all two hundred invoices but did not produce a single strict correct read.
The remaining seven models did not produce a single correct read in the first thirty invoices.
Under our early-stopping rule, we do not simply call them zero.
We record them in the table as zero in the first thirty.

[VOICE:NARRATOR] [PARAGRAPH:hiz_dogruluk]
Our sixth question is about speed: among the models that read accurately enough, which one is the fastest?
The answer lies in a single family.
When we plot the speed and accuracy data of all eleven models on the same plane, two models draw the speed–accuracy frontier.
Those two models are the smaller MiniCPM five, the fastest model above the threshold, and the larger MiniCPM five, the most accurate model.
The smaller MiniCPM five model read roughly one hundred sixty-five invoices per minute and reached one hundred forty-seven correct reads.
The larger MiniCPM five model produces one hundred ninety-eight correct reads at sixty-six invoices per minute.
The newly added LFM three model stays behind the larger MiniCPM five at roughly sixty invoices per minute and one hundred fifty-six correct reads.
All nine of the other models sit below the frontier drawn by these two models.
Moreover, the larger MiniCPM five, which is the largest model in the common test, ran faster than seven models smaller than itself.

[PARAGRAPH:coklu]
Our seventh question is what happens when eight invoices arrive at the same time.
The table splits in two.
Running eight separate copies of a model side by side preserves accuracy across all eleven models.
In that setup, speed rose to at least one point three times.
The highest speed gain reached two point four times.
By contrast, sending eight invoices in a single request divides the models into three classes.
Up through the third group, five models had collapsed under batched requests.
Yet those exact same models can read the exact same invoices when we feed them one by one.
For the first time in the third group, two models held their accuracy on batched requests.
The larger MiniCPM five model produced two hundred correct reads, and Qwen three point five produced one hundred ninety-one.
The LFM three model, run after the three common test groups, shows a different behavior.
It dropped partially from one hundred fifty-six down to one hundred forty.

[VOICE:NARRATOR] [PARAGRAPH:ozel_test_secimi]
So who moves on to the upcoming custom test videos?
There is no elimination moving into the custom test; all eleven models go to the custom test.
In the custom test, the full test is run without applying the thirty-invoice early-stopping rule from the common test.
We will proceed in the order we followed in the common test, and our first model in the custom test will be Gemma three.
The common test was litmus paper, and we had given every model the exact same engine.
The custom test is the final exam where we measure how peak yield is obtained from a model using hardened synthetic and real invoices.
In the custom test videos, we will tune our engine to each model's own habits: stripping code fences, enabling thinking mode when needed, and resolving schema mismatches.

[PARAGRAPH:ozel_test_kurulum]
In the custom test, we test every model across four setups, and software support is evaluated in each setup as well.
In the first setup, the model works alone on the ready text from the archive.
In the second setup, the model and OCR work together, and OCR reads the page image.
In the third setup, a vision-language model, or VL in the reader role, reads the image directly.
In the fourth setup, OCR and VL work together; OCR reads, and VL tests it as a second pair of eyes.
The success criterion in the custom test is the principle of accurate or flagged; in other words, the system sets aside any invoice it is not sure about for a human.
Our headline metric here is the silent error rate, meaning an invoice delivered as if accurate when it is actually wrong.
Each custom test video will be released in two parts: in part one we will see the model alone and its software, and in part two we will see the readers and the cost breakdown.

[PARAGRAPH:sonuc]
When we pull together the overall table of our common test series, our conclusions are clear.
In the clean easy test, five out of eleven models beat pure software.
In three of those five models, the difference is statistically significant.
In the hard test, only the larger MiniCPM five passed the threshold, finishing neck and neck with pure software.
In the easy test on degraded invoices, pure software dropped to fifty-five while eight models rose above it.
In the noisy hard test, only three models managed to produce correct reads.
While two models from the MiniCPM family draw the speed and accuracy frontier, separate copies run safely across all eleven models.
Let us also state our shared scope rule: these results show the yield obtained in this test system, with this data and this setup; they are not a verdict on the general capability of the models.
Our invoices are synthetic and in English; each test was conducted as a single run.

[VOICE:CLOSER] [PARAGRAPH:degerlendirme]
Before placing these eleven models on the same table, it was easy to assume that a larger model would beat smaller ones on every task.
We were wrong.
Our measurements show that the picture is much richer than that.
What struck me the most was that the difference between two versions of the exact same size sometimes turned out even larger than the difference between two sizes.
Seeing the easy test stay neck and neck with the previous version in the third version of the LFM family while the hard test suddenly opened up was also very instructive.
That two MiniCPM models from the same family hold both the fastest and the most accurate corners is a striking finding.
That our pure software finished neck and neck with the best model on clean invoices, yet fell behind eight models the moment we degraded the invoice, showed the value of local models in this test setup.
As for the three zeros at the bottom of the table; had we not looked inside the answers one by one, we would have written those models off as failures and moved on.
Yet where all three got stuck was not reading, but packaging or schema.
That is why we are carrying all eleven models into the custom test without eliminating a single one.

[VOICE:NARRATOR] [PARAGRAPH:siradaki]
As we close the common test notebook here, next week's release schedule is ready as well.
Our schedule is clear.
In our next video on Monday, twenty-three November, at seventeen thirty New York time, we will watch the introduction of the vision-language models we will use in the custom test.
On Thursday, twenty-six November, again at seventeen thirty, part one of our first custom test video on the Gemma three model will go live.
Both of our releases air at seventeen thirty New York time.
Stay tuned.
