# 1.1.1.3 — Invoice common test, group 3 · English transcript

One sentence per line. Voices: `[VOICE:HOOK]` hook, `[VOICE:NARRATOR]` narrator, `[VOICE:CLOSER]` closing. 109 sentences. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[VOICE:HOOK] [PARAGRAPH:kanca]
We are on the third and final group day of our common test engine arena, and this time the three largest models of the common test have stepped into the ring.
In this group, on one hand we see the first model to catch up with pure software in reading the entire invoice, our hard test, by extracting one hundred fifty-one of the two hundred invoices completely; on the other hand, we meet a distillation model that sits at zero on the strict scoreboard while the base model it was built upon reads one hundred ninety-two of the two hundred invoices accurately.
On degraded invoices, while pure software falls back to fifty-five, two models in this group reach more than double the pure software score with one hundred forty-three and one hundred forty-four accurate reads.
Even though the common test process is aimed at catching errors rather than squeezing out peak performance, we still got striking results in this final group as well.
Let's examine them together.
Let's begin!

[VOICE:NARRATOR] [PARAGRAPH:turnusol]
For those arriving at our channel straight from a test video, perhaps after searching for a model name, let's state one thing up front: the common test works like litmus paper.
We give every model the same prompt, the same rules, and the same output format; our goal isn't to condemn a model, but to see where each model gets stuck and to separate whether the cause is the model itself or the package we built around it.
That is why some low scores come not from a model's reading ability, but from the answer not being packaged in the format we expect; wherever we see this, we mark it one by one.
Models that get stuck in the common test will be tested again in later custom test videos, with our test engine tuned specifically for each model.

[PARAGRAPH:hesap]
First, let's lay down the rules of this test so we can read the results together.
In the Document Scanning branch of the L-L-M Test Office, three models entered the third and final common test on invoices.
We gave all three models the exact same two hundred invoices seen by the seven models in the previous two groups.
That way, any difference between two models comes from the model itself, not from the invoices.
We split the test into two tiers.
In the first tier, we asked for five core pieces of information from the invoice: number, date, vendor, tax, and total.
In the second tier, we asked for the entire invoice, including all line items.

[PARAGRAPH:puan]
We use two different scoring systems.
The first is the strict system.
We require the right answer to follow a specific format condition.
For an application built on a model to run without trouble, models must stick to this format condition.
The second is the flexible system.
In this system, we check for accurate content without getting hung up on format rules.
These two readings give us valuable insight into both the model's capabilities and the type and amount of software support the model needs.
To take the comparison one step further, we also ran pure software and included its score of one hundred forty-two accurate results out of two hundred clean invoices in both tiers in our overall evaluation.
Let's especially keep in mind that pure software also stood at one hundred forty-two accurate results in the hard test, because we will come back to it when we talk about full reading in this group.

[PARAGRAPH:ortam]
The testing process was carried out on our Asus ProArt H-N seven-three-zero-six laptop, plugged in and set to manual power mode with all settings kept at maximum.
Along with the accuracy results, we will also share the speed data from our measurements.
Because we completed this group's clean text run two days apart, we also ran a control experiment to test whether the power setting affected speed and confirmed there was no difference at all.

[VOICE:NARRATOR] [PARAGRAPH:modeller]
This group has the three largest models of the common test; two of them are around two billion parameters in size, while the bigger sibling of MiniCPM five is the largest in the common test at two point five billion parameters.
We ran all three with Q four quantization under the exact same settings.

[PARAGRAPH:distill]
The first model was the Qwen three point eight distillation model, released by empero-A-I from the community and trained on top of Qwen three point five according to its model card.
This roughly two-billion-parameter model is the one we mentioned in the hook: in our easy test asking for core information, it found the right information on one hundred twenty-five of the two hundred invoices, but it wrapped all one hundred twenty-five of its correct answers inside code fences.
Because those answers do not pass our strict scoring, you see a zero on the table; however, that zero is an artificial figure, because what we have here is a packaging error, not a reading error.
When our test engine is tuned for this model in the custom test video, we won't see this packaging-induced zero, and we will measure where the model actually stands.
Reading fifty-five invoices per minute to place in the middle of the group on speed, the model managed to extract only twenty-nine of the two hundred invoices accurately under flexible reading, where we set packaging aside, in the hard test asking for all information on a document.

[PARAGRAPH:minicpm5_2b]
Our second model was OpenBMB's two-point-five-billion-parameter model, MiniCPM five.
As the largest model in the common test, it read one hundred ninety-eight of the two hundred invoices accurately in our easy test, reaching ninety-nine percent accuracy.
Even on the only two invoices it missed, the output format never broke; every single error was a value error, and by finishing an invoice in under one second, it became the fastest in the group at sixty-six invoices per minute.
The real headline, however, came from the second tier: in the hard test where we asked for the entire invoice, it extracted one hundred fifty-one of the two hundred invoices completely, reaching seventy-five percent accuracy.
Among the seven models across the previous two groups, the highest hard test result was twelve accurate reads; the larger MiniCPM five model became the first to climb past seventy percent in full reading with one hundred fifty-one accurate results.

[PARAGRAPH:qwen35_2b]
Our third contender is the Qwen three point five model from the Qwen family.
Slightly under two billion parameters in size, this model can normally read images as well, but to keep conditions equal for every model in the common test, we gave it text only.
In our easy test, the model read one hundred ninety-two of the two hundred invoices accurately to reach ninety-six percent accuracy, and all of its errors across the eight missed invoices came from values.
In the hard test asking for a full read, it extracted eighty-eight of the two hundred invoices completely, staying at forty-four percent, behind pure software.
With its output format never breaking in either tier, the model was the slowest in this group at fifty invoices per minute.

[PARAGRAPH:temel_ve_damitma]
Now let's return to the second question from the hook: why did two models coming from the same base model produce such different results?
While the base model Qwen three point five read one hundred ninety-two invoices accurately in the easy test, the distillation model trained on top of it stayed at one hundred twenty-five invoices even under flexible reading with the packaging error set aside, opening a gap of sixty-seven invoices between them.
In the hard test as well, the base model produced eighty-eight accurate reads while the distillation model stayed at twenty-nine under flexible reading.
In other words, under this test setup, the distillation process didn't just break the packaging; it also set the reading back.
Still, to be fair, we should also point out this: the model card states that this model begins every response by thinking, whereas in the common test we turn thinking mode off for all models.
That rule may have worked against the model; in the custom test video, we will also test it with thinking mode turned on.

[PARAGRAPH:taban_esleme]
Here we paused and looked again at the question we asked in the earlier videos: do the model and pure software get stuck on the same invoices?
In the easy test, the picture is this clear for the first time: there are fifty-eight invoices that MiniCPM five read accurately and pure software missed, versus only two invoices that pure software read and MiniCPM five missed.
With Qwen three point five as well, against fifty-seven invoices read only by the model, the number of invoices read only by pure software is seven.
Both models left pure software behind in basic reading in a statistically very strong way.
In the hard test, however, the picture changes: although MiniCPM five sits above pure software's one hundred forty-two with one hundred fifty-one accurate reads, there are forty-four invoices read only by the model versus thirty-five read only by pure software, and the gap between them does not pass our statistical test.
That means in full reading, this model has come neck and neck with our rule-based pure software for the first time; they stand in the same territory, though still not on the same invoices.

[VOICE:NARRATOR] [PARAGRAPH:gurultu_neden]
We are at the exact point where A-I models shine.
Because the seventy-one percent score that pure software achieved in tests with clean text dropped to unacceptable levels when noisy text came into play, that is, when real-life scenarios fresh out of a scanner landed on our desk.
After the first two groups, we will now see how our largest models answer the question we asked in our intro video: "Can a small model fill the gap in between?"

[PARAGRAPH:gurultu_kural]
When degrading the invoices, we kept the exact same rule.
We swapped characters that look alike: zero with capital O, one with lowercase l or capital I, and five with the letter S; we also corrupted some of the spaces.
We never turned one digit into another digit.
If we had done that, the information on the invoice would have been destroyed, and neither a model nor a human could have found the right answer.
We didn't erase the information, we only disguised it; the right answer for every invoice remains unchanged.
Then we had the three models and pure software read the degraded versions of the same two hundred invoices.

[PARAGRAPH:gurultu_taban]
Let's look at pure software again.
While it read one hundred forty-two of the two hundred clean documents, when the text became noisy it could hold on to only fifty-five of the two hundred invoices in the first tier.
Rule-based software stops the moment it cannot find the pattern it is looking for; as soon as it sees the letter O where a zero should be, it misses that invoice.

[PARAGRAPH:gurultu_modeller_i]
We put the models through the noisy test and met a striking picture: the Qwen three point five model read one hundred forty-four of the two hundred noisy invoices accurately, while MiniCPM five read one hundred forty-three.
In other words, both models stayed above seventy percent even on degraded invoices, reaching more than double pure software's fifty-five accurate reads.
We do not give a numerical speed comparison here; because the input data for clean and noisy text are different and they were run on separate days, such a comparison could be misleading.
When we checked the documents entering the test one by one, there were ninety-six documents that Qwen three point five read accurately and pure software missed, versus only seven the other way around.
With MiniCPM five, there were ninety-two documents read only by the model against four documents read only by pure software.
Thus, these two models in the two-billion-parameter class didn't just close pure software's gap on noisy text; they turned the table completely upside down.

[PARAGRAPH:gurultu_distill_ve_onceki]
The distillation model Qwen three point eight carried its habit from clean text over here as well, staying at zero in strict scoring because it placed its answers inside code fences; however, under flexible reading where we stripped away the packaging error, it reached ninety-eight accurate reads and left pure software's fifty-five behind.
Looking at this alongside the noisy results of the first two groups, the one hundred three accurate reads by L-F-M two point five in the second group had been the highest score so far; our two models in this group pushed the top noisy text score clearly higher with one hundred forty-three and one hundred forty-four accurate reads.

[PARAGRAPH:gurultu_ii]
In the hardest part of our test, reading the entire content on noisy text, none of the seven models in the previous two groups had managed even a single accurate read across the first thirty invoices.
In this group, that wall came down for the first time, and the models competed all the way to the end of the two hundred invoices.
The MiniCPM five model extracted thirty-five of the two hundred noisy invoices completely along with their line items, and Qwen three point five extracted thirty-one, while the distillation model stayed at ten accurate reads under flexible reading.
In this toughest test, where pure software managed only six accurate reads out of two hundred invoices, MiniCPM five, which had stood neck and neck with pure software on clean text, clearly left pure software behind once noise entered the picture, with thirty-two invoices read only by the model against three read only by the software.
Even so, thirty-five accurate reads out of two hundred invoices shows that noisy full reading remains a tough exam for models of this size.

[VOICE:NARRATOR] [PARAGRAPH:coklu_kur]
Next, we moved on to the real question of an office: what happens when multiple invoices arrive at the same time?
We kept the number of invoices processed at once at eight and distributed this load in three different ways.
Either we packed the invoices into a single request, or we sent them to a single agent at the same time, or we distributed them across separate agents of the model.

[PARAGRAPH:coklu_sonuc]
In the previous two groups, when we packed eight invoices into a single request, accuracy collapsed and the best result was eight accurate reads out of two hundred invoices; in this group, for the first time, accuracy did not collapse when reading core information.
When MiniCPM five received eight invoices in a single request, it read all two hundred of the two hundred invoices accurately; Qwen three point five also held its ground in this setup with one hundred ninety-one accurate reads.
In full reading, however, eight invoices in a single package still exacted a price; the MiniCPM five model slipped slightly to one hundred forty-two accurate reads, while in Qwen three point five the accurate count dropped from eighty-eight to sixty-one.
When we ran eight separate agents of the model side by side, accuracy held steady once again and speed roughly doubled.
We also noticed a family trait: just like its smaller sibling in the first group, the larger MiniCPM five model does not gain any speed when we give eight jobs at the same time to a single agent.

[VOICE:NARRATOR] [PARAGRAPH:sonuc]
Let's bring the results of the third group together.
In reading core information on clean text, the MiniCPM five model climbed to the top tier with one hundred ninety-eight accurate reads and Qwen three point five with one hundred ninety-two, clearly pulling ahead of pure software.
The distillation model's zero, meanwhile, comes from packaging; under flexible reading it reaches one hundred twenty-five accurate reads and will be measured again in the custom test video.
In reading the entire invoice, the MiniCPM five model became the first to climb past seventy percent with one hundred fifty-one accurate reads, though on clean text it stands in the same territory as pure software.
When we degraded the invoices, while pure software faltered to fifty-five, the Qwen three point five model reached one hundred forty-four and MiniCPM five reached one hundred forty-three accurate reads, more than double pure software; in the noisy reading of the hard test as well, they became the first models to break through the zero wall with thirty-one and thirty-five accurate reads.
In the multi-invoice test, the lesson from the earlier groups changed: two models of this size kept their accuracy on core information even when receiving eight invoices in a single request, while separate agents once again preserved accuracy and roughly doubled the speed.
These results show the efficiency we got from these models under this test system, with this data and this workflow; they are not a verdict on the models' general capability, nor are they the final best scores we will get from them.
We will see these models again in the custom tests, where we take each model one by one and push it to its maximum.

[VOICE:CLOSER] [PARAGRAPH:degerlendirme]
For two videos we had been saying that reading an entire invoice was beyond models of this size; in this group I had to take that sentence back, and I do so gladly.
Still, seeing our pure software stand in the same place on full reading for clean invoices reminded me of something important: on a clean document, the real question is not whether the model can read it, but what the model does where rule-based software falls short.
Indeed, the moment we degraded the invoice, two models in this group didn't just stay on their feet; even on degraded invoices they produced as many accurate reads as pure software did on clean invoices, giving the strongest answer yet to the question we asked in the intro video.
The case of the distillation model, in my view, is one of the most instructive scenes in this series; while trying to make a model smarter, you can cause it to lose a basic habit, namely the ability to deliver the answer in the requested format.
To be fair to this model, in the custom test we will also try it the way it wants, with thinking mode turned on.
And the news that pleased me most in the multi-invoice test was this: unlike the models in earlier groups that got confused when we gave them eight invoices in a single request, our two models of this size didn't falter on core information even when taking eight invoices in a single package, and for an office application that is genuinely useful news.

[VOICE:NARRATOR] [PARAGRAPH:siradaki]
We have completed our common test process.
During this process, we also ran the newly announced one point seven billion parameter LFM three model on its own and added its results to our data pool.
In our next video, we will put the performance of eleven models under a general evaluation and give preliminary information about the custom test process.
Stay tuned.
