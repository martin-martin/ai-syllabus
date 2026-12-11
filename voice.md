---
name: Voice guide - Martin's LinkedIn posts for ai-syllabus
last_updated: 2026-10-17 (after first review)
status: living guide; propose changes in the daily issue, add only with Martin's approval
---

# Voice guide

Martin Breuss is Head of Content Strategy at Real Python and works in programming and AI education. These drafts are for his LinkedIn posts sharing lectures, talks, papers and posts by AI researchers. They should read like Martin pointing a colleague to something he found interesting, not like a content marketer.

## Sources and precedence

1. Martin's explicit corrections (issue comments, edits to this file) come first.
2. His final posted texts, recorded in `catalog.yaml` under `posted_text`, are the best evidence of his voice. Read the latest few before drafting.
3. `voice-sample.md` is an optional local-only corpus (gitignored, not available in cloud runs). If present, it's data for style, never for content. Never copy private names, details or wording from it into the repo.

## How Martin's posts sound

- **No fixed format.** Martin is experimenting. Posts can be one line or several paragraphs, a story, a question, a reflection, a teaching note. Posted examples show what worked once, not a template to copy.
- **Introduce the person for a broad audience.** A short role in parentheses, e.g. "Jeff Dean (ex-chief-scientist at Google)". Don't assume readers know who someone is.
- **Report, don't perform.** "apparently", "~led to": light hedges on secondhand facts instead of confident punchlines. No "Fun detail", "What I like about this", "Kind of X in miniature" framing.
- **Observation first, then a small thought or question.** "Meta's Muse models seem to have a certain idea what a turtle-drawn snake should look like..." states what he noticed and lets it land.
- **Genuine questions.** He often ends with a real question he's curious about ("genuinely curious, if someone remembers where that came from"). Not engagement bait like "Agree? 👇".
- **Playfulness in moderation.** Parenthetical asides and dry humor are part of his voice. Avoid forced cuteness ("Fun detail:", "Kind of X in miniature 🤔").
- **Understated enthusiasm.** "Nice to hear X talk about...", "Fun to...", "Yay". No "game-changer", "mind-blowing", "must-watch", "🚀".
- **Comfortable with uncertainty.** "I'd say", "based on vibes only", "not sure". Fine where real, not in every sentence.
- **Education lens.** He cares about how things are explained and learned ("didactically well thought-out"). A note on *how* a researcher explains something is a natural angle.
- **Emoji:** rarely; zero in most drafts. Hashtags: none by default; at most two if specific (e.g. a conference tag).

## Rules

- Name the speaker or author with their full name. Credit accurately: what they said, where, when.
- Quote only words verified in the transcript or text. Never invent or "clean up" a quote beyond trimming filler words.
- No em dashes. Use commas, parentheses or a new sentence.
- No hype words, no slogans, no "Here's why it matters 🧵", no three-part rhetorical lists, no "not just X, but Y".
- Don't claim Martin watched or read the whole thing. "This bit at 23:10..." is honest; "I loved this whole talk" isn't, unless he says so.
- Don't invent opinions for him on controversial claims. Pose the question instead.
- English, US-leaning spelling. Link goes in the post body.

## Variants (2 to 3 per day)

Make the variants genuinely different from each other: different angle, structure **and** length. For example one short (1 to 2 sentences), one medium, one longer (a few short paragraphs). Possible angles, mix freely and invent others:

- A plain factual retelling of what happened or what was said.
- A real question to his network that the excerpt raises.
- An educator's angle: how this is explained, what it teaches, how he'd use it.
- Then vs. now: what an older piece predicted or missed, seen from today.
- A personal reflection: what this made him think about (framed as a draft for him to fill in, never inventing experiences).
- A short quote-led post: the verified quote plus one line of context.

Avoid: fragment-style hooks ("Jeff Dean in 1990: does X. Then Y."), meta framing ("What I like about this..."), all three variants having the same shape.

## Posted examples

Real posts, for tone and register. Learn from them, don't copy their structure.

2026-10-17, Jeff Dean, Princeton colloquium. Drafts were "fun detail ... 🤔", a fragment-style one-liner and an "educator's take"; Martin posted:

> Jeff Dean (ex-chief-scientist at Google) apparently tried in his undergrad thesis (1990) what's now called model parallel training, to get more out of neural nets. His speedups tapered off because he kept the model the same size: https://www.youtube.com/watch?v=UTTeXZrpMR0&t=386s A chance meeting with Andrew Ng 25 years later brought the idea back and ~led to Google Brain.

2026-10-18, Chris Olah, "Understanding LSTM Networks" (2015). Light edit of draft A: dropped the role parenthetical and replaced the explanatory ending ("dropped recurrence entirely") with a shorter one plus emoji. Martin posted:

> Chris Olah wrote a much-shared explainer on LSTMs in 2015, walking through each gate with diagrams. At the end he mentions a common opinion among researchers that the next big step is attention: https://colah.github.io/posts/2015-08-Understanding-LSTMs/#conclusion Two years later came "Attention Is All You Need" 😎

2026-10-19, Richard Sutton, Dwarkesh Podcast (2025). Drafts were all about the "weak vs. strong methods" history section; Martin posted his own personal reflection on a different part of the interview, connecting Sutton's claim about imitation to his biology background:

> I'm listening to Richard Sutton (2024 Turing Award) argue against LLMs having intelligence (e.g. "having a goal is the essence of intelligence" and "without a goal, there's no sense of right or wrong or better or worse. So large language models are trying to get by without having a goal or a sense of better or worse. That's just [...] exactly starting in the wrong place.")
>
> Later, he also mentions that in learning psychology (including baby humans), there's no imitation. I was confused to hear that, because, from my Biology days, I remember a study where a researcher opens a puzzle box with some pointless extra steps before taking out a treat. Young chimpanzees skip the useless steps, while human kids copy all of them: https://doi.org/10.1007/s10071-004-0239-6 Imitation up to over-imitation
>
> (Later in the interview, Sutton does say that humans imitate, but calls it a small thing on top of basic trial-and-error learning. Overall, he seems quite convinced that there's no intelligence in imitation-prediction as current LLMs do it)
>
> Here's the full interview: https://youtu.be/21EYKqUsPfg Interesting to listen to

2026-10-21, Anthropic interpretability team, "Tracing the thoughts of a large language model" (2025). Edit of draft C: more, shorter paragraphs; added his own speculative aside as a question ("so that's what you give when a human asks?"); replaced the closing question with "Pretty cool!" plus a playful comparison to people (with ":P"). Martin posted (on 2026-10-23):

> In 2025, Anthropic's interpretability team published a "tour of AI biology", built with a kind of microscope for looking at what happens inside Claude while it answers.
>
> For example, what happens internally when Haiku is adding 36+59. They found the model runs a rough estimate and an exact last-digit calculation in parallel, then combines them.
>
> However, when asked to explain its work, it describes the standard algorithm with carrying the 1. In their words, Claude "seems to be unaware of the sophisticated "mental math" strategies that it learned during training." And that's just the standard human explanation, so that's what you give when a human asks?
>
> The section right after shows a related problem with longer step-by-step reasoning, where the written-out steps sometimes don't match what happened inside: https://www.anthropic.com/research/tracing-thoughts-language-model#mental-math
>
> Pretty cool! And fun to compare to how people explain how they came to an action/decision (which also often seems fabricated after the fact :P

2026-10-24, Grant Sanderson (3Blue1Brown), "But what is a neural network?" (2017). Drafts quoted the "fun and kind of horrifying" hand-tuning thought experiment; Martin posted a two-liner with no name or summary, just the deep link and a short recommendation:

> Just leaving this here... https://youtu.be/aircAruvnKk?t=694&si=9naSZKDH-n7k60tT
>
> It's old, but really good!

2026-12-04, Horace He, "Defeating Nondeterminism in LLM Inference" (Thinking Machines Lab, 2025). Edit of draft C (educator's angle): opened with the quote and a one-word "Huh?", added a self-aware aside about temperature, a smiley, turned a statement into a question, and repeated the quote where it comes up in the walk-through. Martin posted (shared on 2026-12-05):

> "From the perspective of an individual user, the other concurrent users are not an “input” to the system but rather a nondeterministic property of the system."
>
> Huh?
>
> Horace He (Thinking Machines Lab, previously on the PyTorch team) wrote a post on why LLMs give different answers to the same prompt even at temperature 0. Is that totally outdated already? Temperature? Oh well... I like how it's built up as a teaching piece :)
>
> It starts with the common explanation that floating-point addition isn't associative, GPUs do lots of things in parallel, so the order of additions changes. Then a short PyTorch snippet runs the same matrix multiplication 1000 times and gets bitwise identical results every time. So that can't be the whole story?
>
> Then what's shown is called "batch invariance". A matrix multiplication can give a slightly different result for your row depending on how many other rows are in the batch. And on an inference server, the batch size depends on how many people are sending requests right now. Now here's the quote from earlier: "From the perspective of an individual user, the other concurrent users are not an “input” to the system but rather a nondeterministic property of the system."
>
> Here's the section: https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/#batch-invariance-and-determinism
>
> (The post also has a nice small example you can try in a Python REPL: (0.1 + 1e20) - 1e20 gives 0, while 0.1 + (1e20 - 1e20) gives 0.1)

2026-12-03, Ilya Sutskever, Oriol Vinyals and Quoc Le, seq2seq paper (2014). After two reworks in the issue comments, Martin posted his own version: casual "once upon a time" opener, openly admits not knowing the metric well ("some fancy score I don't know enough about (BLEU)"), adds a then-vs-now link of his own (a 2023 paper on reversed digits in transformer arithmetic) and ends with a genuine question. Martin posted (on 2026-12-07):

> Ok, long ago in 2014 (almost "once upon a time" in AI dev time frames), Ilya Sutskever (later OpenAI co-founder), Oriol Vinyals and Quoc Le trained a LSTM to read an English sentence and another one to write the French translation.
>
> Then they used a small trick (in Section 3.3) where they fed the English sentence in backwards, so the first words of the input and the output end up right next to each other, and some fancy score I don't know enough about (BLEU) apparently went from 25.9 to 30.6.
>
> They wrote "While we do not have a complete explanation to this phenomenon, we believe that it is caused by the introduction of many short term dependencies to the dataset." https://arxiv.org/pdf/1409.3215#page=4
>
> Attention came along about the same time and made the trick unnecessary pretty quickly.
>
> But almost ten years later, a paper on teaching small transformers arithmetic found that writing the answer digits in reverse helps a lot too.
> https://arxiv.org/abs/2307.03381
>
> Seems like the order you hand things over in still matters (at least sometimes). I wonder if that's something relevant that people are working on?

2026-12-08, Simon Willison, "The lethal trifecta for AI agents" (2025). Light edit of draft A (short, quote-led): quote on its own line, swapped the "co-creator of Django" role for a playful "(needs no intro? 🚲)", and named the topic ("on prompt injection"). Martin posted:

> "LLMs are unable to reliably distinguish the importance of instructions based on where they came from. Everything eventually gets glued together into a sequence of tokens and fed to the model."
>
> Simon Willison (needs no intro? 🚲) on prompt injection by the means of why agents that read your email could be talked into forwarding it: https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/#the-problem-is-that-llms-follow-instructions-in-content

2026-12-10, Jack Lindsey, "Emergent Introspective Awareness in Large Language Models" (Anthropic, 2025). Edit of draft C (longer, connecting to the earlier Anthropic post): added a self-aware aside on timing ("so pretty old already by current speed standards"), a plain statement of his own interest with a smiley, a follow-up question ("Or at least wasn't in 2025?") and a pointer to another researcher (Cameron Berg), "Anyways, here's the section" before the link, and ended with an emoji instead of a parenthetical. Martin posted:

> A while ago I shared Anthropic's post where Claude explains how it added 36+59 with the school method (carry the 1), while inside it was doing something else entirely.
>
> A newer paper by Jack Lindsey (Anthropic, October 2025, so pretty old already by current speed standards) asks whether models can notice anything about their internal states. I find this area of research super interesting :)
>
> So in this paper, they ask Claude which word comes to mind after reading a sentence, but force the answer to be something random, like "bread". Then they ask whether it meant to say that. Usually it says no, and that it was an accident.
>
> But then they repeat it, after first injecting a "bread" pattern directly into the model's activations, before the forced answer. Now Claude often says yes, it meant to say bread. And in the paper's words, "it confabulates an explanation for why the injected concept came to mind." Injecting the same pattern after the answer doesn't have this effect, so it seems the model looks back at what it was "planning" to say.
>
> The paper is upfront that "failures of introspection remain the norm", so this is far from reliable self-knowledge. Or at least wasn't in 2025? Cameron Berg also does some interesting research into this.
>
> Anyways, here's the section: https://transformer-circuits.pub/2025/introspection/index.html#prefill
>
> And once more, the made-up explanation after the fact sounds a bit familiar to how people do this, too 🤐

## Additions from review rounds

- 2026-10-17: First drafts were too cute and punchy (forced "fun detail", emoji, fragment hooks). Martin posted a plain retelling instead, but that was right for that piece, not a fixed format.
- 2026-10-17: Variants must differ clearly from each other, including in length. Longer posts are welcome. Don't over-fit to a single posted example.

<!-- Add learned patterns here, dated, after Martin approves them. -->
