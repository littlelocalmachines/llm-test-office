# 1.1.1.1 — Invoice common test, group 1 · English transcript

Text in the order it was voiced. Voices: `[VOICE:HOOK]` hook, `[VOICE:NARRATOR]` narrator, `[VOICE:CLOSER]` closing. 112 lines. Numbers, letters and versions are spelled for the voice (e.g. 'L-L-M', 'Q four'). This is the text that was voiced in the video.

[VOICE:HOOK] [PARAGRAPH:kanca]
The common test engine we talked about in our introduction videos has become our arena, and our four smallest models stepped into this arena.
Even though the common test process is aimed at finding flaws rather than getting maximum performance, we got some very nice results.
Let's examine them together.
Let's begin!

[VOICE:NARRATOR] [PARAGRAPH:turnusol]
For those who came to our channel straight from a test video, perhaps by searching for the name of a model, let's say one thing up front: the common test works like litmus paper.
We give every model the same prompt, the same rule, and the same answer format; our aim is not to condemn a model, but to tell apart which model gets stuck where, and whether the reason it got stuck is the model itself or the package we set up.
For that reason, some low scores come not from a model's reading ability, but from the answer not being packaged in the format we expected; wherever we see these, we mark them one by one.
Models that get stuck in the common test will be tested again in the upcoming custom test videos, with our test engine tuned for each model.

[PARAGRAPH:hesap]
First let's lay down the rules of this test so that we can read the results together.
In the Document Scanning branch of L-L-M Test Office, the four smallest models entered the first common test on the invoice topic.
We gave all four models the exact same two hundred invoices.
That way, any difference that comes out between two models comes not from the invoice, but from the model itself.
We split the test into two tiers.
In the first tier, we asked for five basic details of the invoice: number, date, seller, tax, and total.
In the second tier, we asked for the entire invoice, together with its line items.

[PARAGRAPH:puan]
We use two different scoring systems.
The first is the strict system.
We require the correct answer to follow a specific format condition.
For an application built on top of a model to run without trouble, models have to stick to this format condition.
The second is the flexible system.
In this system, we check for correct content without getting caught up in the format condition.
These two different readings bring us valuable information about both the abilities of the models and the kind and amount of software support that needs to be given to a model.
To take the comparison one step further, we also ran plain software and included its results in the overall evaluation.

[PARAGRAPH:ortam]
The testing process was carried out on our Asus ProArt H-N seven-three-zero-six laptop while the device was plugged in and with manual mode selected as the power mode, where all settings are kept at maximum.
For the measurements, we will share not only the accuracy results, but also the speed data.

[VOICE:NARRATOR] [PARAGRAPH:modeller]
There are four models in this group, and all of them are under two billion parameters.
The four models come from four different publishers.
We ran all four of them with Q four quantization and the exact same settings.

[PARAGRAPH:minicpm5]
The first model was OpenBMB's one-billion-parameter model, MiniCPM five.
In our easy test, where we asked for the basic details, the model read one hundred forty-seven out of two hundred invoices correctly.
Reading each invoice in under half a second, this model couldn't give a single correct answer in the hard test where we included all the information on a document; in fact, among the hard test answers, some of the replies weren't even readable.

[PARAGRAPH:gemma3]
Our second model is Google's Gemma three model.
The model contains one billion parameters.
In our easy test, the model read one hundred forty out of two hundred documents correctly.
This seventy percent score drops to zero in the strict reading, and in the hard test as well.
The reason is not its reading; the model wraps the correct answer between code markers, which means this is a packaging error.

[PARAGRAPH:llama32]
Our third contender is the Meta-built Llama three point two model.
Having one billion parameters like our first two contenders, the model was able to read three out of two hundred invoices correctly in the flexible evaluation of the easy test.
As you might guess, just like its first two rivals in the hard test, and just like Gemma in the strict evaluation, it couldn't pull off a successful read.
The biggest mistake behind the model's lower performance compared to the other two models was that in its outputs, the model put numbers inside quotation marks and wrote them as text.

[PARAGRAPH:smollm2]
Our fourth model is the largest of the group: SmolLM two, from the Hugging Face family.
Our last model, with one point seven billion parameters, gave the exact same result in both the strict and flexible readings of the easy test, reading one hundred twenty-seven out of two hundred invoices correctly.
We can clearly see the difference when it comes to speed.
This model does a single read three times slower than MiniCPM.
Despite falling behind plain software, with its seventy-one percent success rate, and behind the first two models, it became our first model not to score zero on the hard test, giving four successful results on the task of reading the full length of two hundred invoices.

[PARAGRAPH:taban_esleme]
Here we paused and looked at one more thing: do the model and plain software get stuck on the same invoices?
There were forty-one invoices that MiniCPM read correctly and plain software missed.
And the number of invoices that plain software read correctly and MiniCPM missed is thirty-six.
The two read roughly the same number of invoices, but not the same invoices.
Our statistical test did not find the difference between them significant either.
On a clean invoice, a model of this size is not noticeably better than rule-based software; it is different from it.

[VOICE:NARRATOR] [PARAGRAPH:gurultu_neden]
We are at the exact point where AI models shine.
Because the seventy-one percent score that plain software got in tests with clean text dropped to unacceptable levels when noisy text came into play, that is, when real-life scenarios landed on our table.
In a moment we will see what the models do in the truly tough part of our tests.

[PARAGRAPH:gurultu_kural]
When we degraded the invoice, we set a rule.
We only swapped characters that look like each other: zero with capital O, one with lowercase L or capital I, and five with the letter S.
We never turned one digit into another digit.
If we had done that, the information on the invoice would have vanished, and neither a model nor a human could have found the right answer.
We didn't erase the information, we only hid it; the correct answer for every invoice stands unchanged.
Then, in the first tier, we had the four models and plain software read the degraded versions of the same two hundred invoices.

[PARAGRAPH:gurultu_taban]
Let's look at plain software again.
While it read one hundred forty-two of the two hundred clean documents, when the text became noisy that number dropped to fifty-five.
In a rule-based system, this loss is considered huge.
Moreover, even if a very long and varied development effort were pursued to make the software flawless, that peak might never be reached.
With vision-capable models, which aren't in our first models but which we will bring in later, there won't be a need to bear that cost, and that peak will be reachable with the help of a model.
That is the exact reason we are here: to find this out.

[PARAGRAPH:gurultu_minicpm]
We put the models through the noisy test, and our first model, MiniCPM five, got a score of ninety-one out of two hundred invoices.
It was a loss nowhere near what the software suffered.
There was no shake-up on the speed side either; the model read the noisy invoice in under half a second too.
We don't give a numerical speed comparison here; since the input data of clean and noisy text is different, such a comparison could be misunderstood.
When we checked the documents entering the test one by one, there were fifty-six documents that plain software couldn't read but the model did, while the reverse was true for twenty documents.
Even though it's hard to read much into that difference on a clean document, the shifting scores once noise enters the picture bring us back to our first question.
We had asked whether AI models could close the gap between software and full accuracy; even in the common tests, we seem to be getting a partial yes.

[PARAGRAPH:gurultu_digerleri]
SmolLM two gave the exact same score as MiniCPM, reading ninety-one out of two hundred noisy documents correctly; models from two separate publishers met at the same score.
Gemma repeated the exact same output mistake it made when reading clean documents; but when we evaluate it by the right content, it made one hundred three successful reads out of two hundred documents, and judged from that angle, it became the most successful noisy-text reader of the night.
Llama, on the other hand, couldn't make a single successful read in the first thirty invoices, so the test was stopped there.

[PARAGRAPH:gurultu_ii]
In the hardest part of our test, reading the full content of noisy documents, none of the models could make a single correct read in the first thirty documents, so the test was stopped.
Plain software, meanwhile, achieved a score of six out of two hundred in this tough test.

[VOICE:NARRATOR] [PARAGRAPH:coklu_kur]
Next we moved on to an office's real question: what happens when more than one invoice arrives at the same time?
We kept the number of invoices processed at the same time at eight, and distributed this load in three different ways.
We either put the invoices inside a single request, or sent them all at once to a single agent, or distributed them across separate agents of the model.

[PARAGRAPH:coklu_sonuc]
When we put eight invoices inside a single request, accuracy collapsed.
MiniCPM, which read most of the invoices when we gave them one by one, read only one out of two hundred invoices correctly this time.
That is an artificial result; the model was able to read the very same invoices when we gave them one by one.
When we give eight jobs at the same time to a single agent, accuracy holds up, but speed does not increase; in fact, it drops slightly.
With separate agents, on the other hand, accuracy stayed in place.
Speed approached two times in MiniCPM, and went slightly over two times in SmolLM.
The reason we don't get an eight-fold speedup from eight agents is that all the agents share the same graphics card.

[VOICE:NARRATOR] [PARAGRAPH:sonuc]
Let's bring the results of the first group together.
On the job of reading basic details from clean text, MiniCPM went above seventy percent and SmolLM stayed below it; both were in the same region as plain software.
Gemma's zero and Llama's unsuccessful result come from packaging, and will be measured again in the custom test videos.
When we degrade the invoice, plain software stumbles while two models stay on their feet, and the gap between them becomes statistically significant.
On the job of reading the entire invoice, the best result was four out of two hundred invoices.
In noisy text, none of the models could give a single right answer in the first thirty invoices.
In the multi-job test, putting multiple invoices in a single request broke accuracy, whereas separate agents kept accuracy intact and roughly doubled the speed.
These results show the performance we got from these models in this test system, with this data, and with this way of working; they are not a verdict on the models' general ability, and they are not the final best scores we got from these models.
We will see these models again in the custom tests, where we take each model one by one and push it to the maximum.

[VOICE:CLOSER] [PARAGRAPH:degerlendirme]
Honestly, it surprised me that such a small model could read the basic details of an invoice in under half a second.
Still, I can't ignore that on a clean invoice, a piece of software working with simple rules stands in the very same place.
We got the real answer when we degraded the invoice.
While the software stumbled, two separate models stayed on their feet and gave the first measured answer to the question we asked in our introduction video.
Gemma's case is, to me, the most instructive part of this video; it reads the document, even on a noisy invoice, but can't hand over the answer.
I want to see in the custom test whether this gets fixed with a simple setting.
The full-invoice reading job, on the other hand, seems to be beyond the size of this group.
And the lesson I take from the multi-job test is this: giving the model jobs one by one yields more accurate results than piling them all in front of it at once; and the fastest option is usually to give one job each to separate agents of the model.

[VOICE:HOOK] [PARAGRAPH:siradaki]
In the next video, the second group will be put through the common test.
These are Liquid AI's L-F-M two and L-F-M two point five models.
Alongside them is Qwen three, from the Qwen family.
The first two are the older and newer versions of the same family, and their sizes are identical down to the last parameter.
In that video, we will look at what changes when the version changes, using the very same invoices.
How much difference do you think a new version of the exact same size makes?
Stay tuned.
