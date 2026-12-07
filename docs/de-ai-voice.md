# De-AI Voice: Keeping Posts Human

Findings from a deep-research run (2026-12-07) on how LLM-generated prose is recognized and how
to edit it out. Use this as an editing pass on every post, after the content is right.

## The editing order

Mechanical style fixes are the *least* effective part. Work top to bottom; each step matters more
than the one after it.

1. **Cut meta-commentary.** The text explaining itself is the strongest tell. Kill sentences
   like "here's the thing nobody says out loud:", "this is the step that makes it click",
   "what makes the difference:", "one honest admission:", "so, to the plumbing." Say the thing,
   don't announce it.
2. **Add real specificity.** A number, a dated test run, a real failure story ("Ollama ran
   password-less on my network for weeks"), an own opinion. Specificity is cheap to verify and
   expensive to fake, and it beats any wording trick. If a post's TODO list says "evidence
   missing", fixing that IS the de-AI pass.
3. **Restructure before polishing.** Reorder sections, cut redundancy, vary paragraph shapes.
   AI drafts make every paragraph the same shape, which also reads worse.
4. **Sentence level last:** vary lengths, cut filler, fix the tells below. Read the post aloud
   (or via TTS) and listen for the monotone metronome.

## Tells to hunt for

- **Contrast constructions**, the measured tell family: "it isn't X, it's Y", "not just X but Y",
  "but here's the truth", "here's what nobody's saying". Keep at most one per section; a bare
  "But" does the same job.
- **Rule of three and stacked epigrams.** Three-part lists, three-clause sentences, bolded
  aphorisms ("They think well. They type for free. ..."). One punchy line per post, never two
  staccato salvos near each other.
- **Bold-lead bullets everywhere** (`**Lead-in:** rest`). Fine for FAQ and fine-print lists,
  a tell when every list in the post looks like it.
- **Buzzwords:** delve, leverage, seamless, robust, navigate (metaphorical), landscape, realm,
  tapestry, multifaceted, nuanced, foster, showcase, embark on a journey, furthermore, moreover,
  in conclusion. ("Delve" was *the* single indicator 2023–2025; tell lists shift with every
  model version, so re-check rather than trusting old lists.)
- **Em-dash rate.** Human average ≈ 5 per 10,000 words; most model families run 7–9× that.
  Rule of thumb: at most one per two paragraphs, and swap the rest for commas, periods, or
  delete the clause. (Weak signal on its own: people judge em-dash-heavy text as AI mostly by
  feel, and experienced writers use them too.)
- **Recap and self-praise endings.** "In this post we'll..." intros, "Where this leaves me" /
  summary blocks that restate what was just said, sentences rating the setup ("makes it click").
- **Forced sass.** Nicknames and quips that try too hard ("eager intern", "micromanager") are a
  tell in LinkedIn hot-take prose. In a technical post with real content they can pass if earned;
  if in doubt, name things plainly.
- **Self-labeling honesty.** "One honest admission", "I won't claim more than that" as a
  flourish. Real candor is a fact in the text ("I haven't measured the cost"), not an adjective
  about the candor.

## What does NOT work

- Synonym swaps and "humanizer" tools. Detectors weigh structure and rhythm, not vocabulary
  swaps; unusual Unicode or emoji at odd spots are themselves counted as humanization traces.
- Chasing detector scores. Scores flag clean technical prose, lab reports and non-native
  English (a 2023 study: 7 detectors falsely flagged 61% of TOEFL essays by non-native writers;
  simplified word choice pushed 5% → 57%). A low score is a hint, never proof. Do not write to
  the detector.
- Removing every "AI tell" mechanically. Uniformly un-telled prose reads flat; the point is
  irregularity and a real point of view, not a checklist.

## Tooling (optional)

- `write-good` (npm): flags passive voice, weasel words, "there is/are" openers, adverbs,
  clichés. Can run as `npx write-good <file>.md`.
- Vale as a repo/CI guardrail for terminology consistency.
- Yardsticks: Google developer documentation style guide (conversational but not frivolous,
  second person, active voice, short plain words); Microsoft Writing Style Guide ("make every
  word matter").

## Sources

- TechCrunch (2026-10-01) on the Graphite study: 13,000 phrase-level tells; "this matters" 116×,
  "why X matters" 92× in frontier models. techcrunch.com/2026/10/01/opus-5-5-loves-to-tell-you-this-matters-and-other-ai-writing-tells/
- Pangram, "9 Signs of AI Writing, Backed by Data": bullet lists 3 vs 28 per 10k words, triads
  4×, em-dash rates, AI-style headers, humanization traces. pangram.com/signs-of-ai-writing
- The Conversation: em-dash/word-spotting "more art than science"; RLHF hypothesis (Alex Hern).
  theconversation.com/too-many-em-dashes-weird-words-like-delves-spotting-text-written-by-chatgpt-is-still-more-art-than-science-259629
- Jim the AI Whisperer: "Why 'delve' is an obvious sign of AI writing".
  jimtheaiwhisperer.substack.com/p/why-delve-is-an-obvious-sign-of-ai
- Hunting the Muse: contrast formulas, rule of three, forced sass. huntingthemuse.net/library/how-to-tell-if-writing-is-ai
- Humanetext, editing checklist (order of steps, specificity rule, mechanical layer is least
  important). humanetext.com/blog/editing-checklist-for-ai-generated-content
- Leap / Eyesift / aihumanizerlab: perplexity & burstiness, false positives, genre effects.
- Stanford 2023 false-positive study (via Leap tryleap.ai/learn/perplexity-vs-burstiness).
- Google developer documentation style guide: developers.google.com/style
- Microsoft Writing Style Guide: learn.microsoft.com/en-us/style-guide/welcome/
- DEV, "Making AI-Drafted Docs Sound Human" (write-good, Vale): dev.to/unaimytext_app/...