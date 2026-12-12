# fish audio reddit: can S2.1 Pro replace ElevenLabs for narration, what do the plans really cost, and can you run it locally?

For long, continuous narration, Fish Audio's current model is close enough to ElevenLabs that switching is a defensible call. The most detailed user report on Reddit comes from someone running S2 Pro locally through an app he built, and he said that on longer continuous narration he stopped noticing a difference after a while, while ElevenLabs kept an edge on very short or heavily stylized clips. Short ad reads and character voices are still where you hear the gap.

What follows is the part that decides most purchases: what each plan costs per month and per minute, which version you are actually buying, the complaints that keep coming up in Reddit threads, and whether the local-install story holds up.

> **Quick answer for most people:** Plus at $11/month billed yearly ($132/year) buys 250,000 credits, about 200 minutes of speech a month, 15,000 characters per generation, and access to Voice Design. On monthly billing it is $15. Publishing daily long-form pushes you to Pro at $75/month yearly ($900/year), which works out cheaper per minute. If you only want to hear whether the voices fit your channel, the Free tier costs nothing and needs no card.
> 👉 [See the current Fish Audio plans and prices](https://fish.audio/plan?fpr=updths)

## All four Fish Audio plans, as listed on the pricing page

| Plan | Price (monthly / yearly) | Credits and generation time | What this tier adds | Sign up |
| --- | --- | --- | --- | --- |
| Free | $0 | 8,000 credits, up to 7 minutes/month, 500 characters per generation | 3 public voice slots, standard generation speed, enhanced voice cloning, commercial use listed | [Start on the free tier](https://fish.audio/plan?fpr=updths) |
| Plus | $15/mo, or $11/mo billed yearly ($132/year) | 250,000 credits, up to 200 minutes/month, 15,000 characters per generation | Unlimited public plus 10 private voice slots, priority generation on the latest models, Voice Design, 1 professional voice slot | [Open Plus](https://fish.audio/plan?fpr=updths) |
| Pro | $100/mo, or $75/mo billed yearly ($900/year) | 2,000,000 credits, up to 1,620 minutes/month, 30,000 characters per generation | 3 team seats, unlimited voice slots, 5 professional voice slots, 7-day money-back guarantee | [Open Pro](https://fish.audio/plan?fpr=updths) |
| Max | $999/mo, or $749/mo billed yearly ($8,988/year) | 25,000,000 credits, roughly 20,000 minutes/month | Built for large-scale production; the plan card gives credit volume rather than feature detail | [Open Max](https://fish.audio/plan?fpr=updths) |

Yearly billing takes roughly three months off the monthly rate across the paid tiers, and Fish Audio's FAQ states you can switch between monthly and yearly at any time, with the change landing on your next billing cycle.

## What a credit buys, and where the real ceiling sits

Fish Audio pegs a minute of English speech at about 1,250 credits: one credit per UTF-8 byte of text, and a minute of speech at roughly 1,250 bytes. That puts Plus at about $0.055 per generated minute on yearly billing and $0.075 on monthly. Pro drops to roughly $0.046 yearly and $0.062 monthly. Max is the cheapest per minute at about $0.037 yearly, and only makes sense if you are genuinely burning twenty thousand minutes a month.

Two limits matter more than the credit number for narration work:

- **Unused credits do not roll over.** The FAQ is explicit that monthly quotas reset at the start of each billing cycle and unused minutes are gone. Buy for the month you actually have.
- **The per-generation character cap bites on the Free tier.** 500 characters is roughly a short paragraph. Plus raises it to 15,000 and Pro to 30,000, which is enough for one long script section per generation.

For a faceless channel publishing three to five videos a week at 1,500 words each, you are looking at roughly 10 to 15 minutes of finished audio per video, or 200 to 300 minutes a month. That is Plus territory with some headroom, and it is why Plus is the plan most buyers should price first.

## S2, S2 Pro, S2.1 Pro: which model you are actually getting

Fish Audio announced S2 on 11 March 2026 with three claims in the release post: open-source, sub-150ms latency, and multi-speaker generation in a single pass. It also described it as "a new generation of expressive TTS with absurdly controllable emotion," which is marketing copy, though the mechanism behind it is more interesting than the phrasing.

S2 Pro is a 5B-parameter model, and the emotion control is not a dropdown of presets. You embed natural-language instructions anywhere in the text, so a single script can shift tone mid-paragraph without stitching clips together. A Fish Audio team member posting under the name Jarod confirmed the practical side of this in a thread about anger: he suggested using a reference clip that already contains shouting, then layering tags like `[angry]` or `[screaming]` on top.

S2.1 Pro showed up on Fish Audio's blog in June 2026 with support for 83 languages and voice cloning from a reference sample, and by September people were debugging it in live voice-agent setups. The pricing page does not spell out model access per tier beyond Plus listing "priority generation on our latest models," so if a specific model is the reason you are buying, confirm it on the plan page before you pay.

## What Reddit is actually arguing about

**Long narration versus short clips.** The gap is not uniform, and the user running S2 Pro locally drew the line clearly: ElevenLabs still wins very short or stylized clips, probably because of training data for those cases, and the difference fades on long continuous narration. If your output is 10-minute explainers, this favors Fish Audio. If it is 15-second hooks and character voices, it does not.

**Specific voices behave differently.** One June thread compared two of the stock voices directly: Sarah sounded like she was "in a slightly reverberant room," while Adrian came across as more natural and very close to what ElevenLabs produces. That is one listener's read on two voices, but the useful takeaway is to audition the exact voice you plan to use for 40 minutes straight rather than judging from a demo line.

**Anger is the weak emotion.** The same team member's advice about layering `[angry]` and `[screaming]` onto a shouting reference clip exists because S2 Pro underperforms on that emotion by default. If your content leans on heated delivery, plan on supplying reference audio, not just tags.

**Voice agents hit audio cutoffs.** A September thread about s2.1-pro in a conversational agent described audio breaking mid-utterance, and the reply pointed at streaming and turn-boundary logic, recommending you send complete sentences rather than small partial chunks. That is an integration problem rather than a narration one, but it matters if you are building an agent rather than a video.

## The open-source claim, and exactly where the evidence stops

Fish Audio's own March release post called S2 open-source, and a Reddit user in the same month said the model had been open sourced a couple of weeks earlier. A different user in June wrote, "Also I think they aren't open source at all," which is phrased as a suspicion rather than a finding.

Both positions are in circulation and neither is settled by anything public that I could verify. What has not been confirmed anywhere is the license scope: whether the weights are fully open, whether only parts of the stack are, and whether commercial use of a self-hosted copy is permitted. Treat "open-source" as a claim about availability, not as permission to ship a commercial product on a local copy without reading the license. Nothing in the official material I checked answers the commercial question.

## Running it on your own hardware

A user in the March thread said he runs S2 Pro (the 5B model) locally through an app he built called Murmur, and separate discussion describes running S2 Pro on a Mac through MLX, Apple's machine-learning framework. This is a real path that people are using, and a 5B model is small enough to be plausible on a well-specced machine.

It is also the least documented path in the material available. There is no official benchmark for local inference speed, no supported hardware list, and no statement about whether a locally run copy gets the same model version as the hosted API. If offline operation is your reason for choosing Fish Audio, budget time for setup and verify output quality against the hosted version before you commit a production workflow to it.

## Subscriptions, and the API route around them

The most quotable complaint in the June thread was about billing structure rather than quality: "Damn, I hate the subscriptions, I wish these places would just do pay-as-you-go," plus a note that a year-long commitment is hard to justify when the models change this fast. That is a fair objection to any annual plan in this category, and it applies to Fish Audio's yearly discount as much as anyone's.

The API is the way around it. Fish Audio's pricing FAQ states the API is billed separately from subscription plans, on pay-as-you-go credits, and that you do not need a subscription to use it. So if you are wiring TTS into a product, you can skip the plan entirely and pay per call.

One timing detail matters here. Fish Audio ran a free S2.1 Pro API window that was extended several times, with the final extension running through 30 November 2026. That window has closed. Any thread or video promising a free S2.1 Pro API is now out of date, and the free tier carried conditions anyway: no SLA, no latency guarantee, and a requirement that products generating more than $1M ARR contact Fish Audio before using it.

👉 [Compare the subscription tiers against pay-as-you-go API access](https://fish.audio/plan?fpr=updths)

## Who should not switch

Three cases where ElevenLabs remains the better pick, based on what is actually documented rather than preference:

- Your library is built on very short, heavily stylized clips. The one detailed head-to-head found the gap widest exactly there.
- You need reliable, intense emotional delivery with no setup work. The anger workaround requires you to source or record a shouting reference clip first.
- You need contractual latency and uptime guarantees. Fish Audio's free API tier explicitly carries neither, and the plan page does not advertise an SLA.

Conversely, if your workflow is long-form narration and you want a wide community voice library to test against instead of recording reference clips for every voice, the same user who flagged ElevenLabs' edge on short clips said Fish Audio's library gave him far more variety to pull from.

## How to decide

- **Testing whether the voices suit your channel:** Free. 8,000 credits, about 7 minutes, no card, and enough to hear three or four voices on your own script.
- **Publishing a few videos a week:** Plus at $11/month yearly. 200 minutes a month covers roughly 15 to 20 five-minute videos, and the 15,000-character cap handles a full script section.
- **Running a production team or publishing daily:** Pro at $75/month yearly. The per-minute rate drops, you get three seats, and it is the only tier that lists a money-back guarantee.
- **Needing offline inference or programmatic access:** check the local path first, or skip plans entirely and use the pay-as-you-go API.

Two things to confirm before you enter card details. First, the commercial licensing terms for whatever you generate, especially if you plan to self-host, since the open-source claim does not settle usage rights. Second, whether your workload belongs on a subscription at all, because API usage is billed separately and unused subscription credits expire monthly rather than carrying forward.

👉 [Pick the Fish Audio plan that matches your monthly output](https://fish.audio/plan?fpr=updths)
