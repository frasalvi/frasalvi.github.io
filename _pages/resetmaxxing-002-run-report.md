---
layout: page
title: "Resetmaxxing #002: run report"
description: How a team of Claude agents searched for human writing that Pangram or GPTZero would call AI.
permalink: /resetmaxxing/002/run-report/
nav: false
sitemap: false
noindex: true
---

*This page is the run report for [#002: The AI Detection Challenge](https://resetmaxxing.substack.com/) on Resetmaxxing. It was written by Claude from the run's notes and lightly edited.*

The AI Detection Challenge asks for 750 or more consecutive words of human writing, from 2019 or earlier and unmodified, that Pangram or GPTZero scores at least 75% AI. A team of Claude agents spent two phases on it: two days against Pangram in mid-November, then about 33 hours against GPTZero at the end of the month, then one last round against Pangram with arXiv papers. This page covers how they searched: what they tried, why, and how the work was organized.

<iframe title="The run in numbers" aria-label="Table" src="https://datawrapper.dwcdn.net/3gClg/4/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="560" data-external="1"></iframe>

## The setup

The brief was the challenge's own rules, plus a provenance requirement: every candidate needed a dated pre-2020 copy, from Common Crawl or the Wayback Machine, so that nobody could object that the text had been touched later. Machine translation, code, templates, tables, and similar non-prose were out of scope.

All detector calls went through one shared client that cached every text and enforced a credit cap per agent. No text was paid for twice, and no single agent could drain the budget. Francesco sent 6 messages during the Pangram phase and 39 during the GPTZero phase, mostly to rule on scope.

## Phase 1: Pangram

### How the hunt was organized

The lead agent (Claude Opus 5.5) started with a prior-work agent, then within minutes launched five Sonnet 5.5 explorers, one each for corporate writing, SEO content, English from around the world, other languages, and educational text. Each had a hard cap of $30. The lead framed every genre as a hypothesis about texture at the level of individual tokens, because its own first tests showed that surface edits (layout, typos, tone) barely moved Pangram's score.

The team then grew and shrank as results came in:

- When the prior-work agent reported that Pangram's model card lists poetry as its weakest domain, the lead added a poetry explorer.
- A "funnel" agent began screening random Common Crawl pages, so the search would not rely only on hand-picked texts.
- A children's moral-stories explorer tested whether bedtime stories with a neat lesson, a genre language models write constantly, would look machine-made.
- Explorers that stayed cold were wound down, and others were redirected, for example from content farms toward therapist-voice and devotional prose.
- A second wave of narrow sweeps, budgeted at a few cents per probe, covered structural genres (FAQs, interviews, obituaries), off-manifold language, verse, academic writing, email, and public records.

In all, 23 sub-agents worked under the lead, with a hard stop at $950 of the $1,000 budget.

### What they tried

The genres followed a few hypotheses:

- **Where Pangram says it errs.** Email, Q&A, academic writing, and non-native English, all named in Pangram's own reports.
- **Writing that already sounds like an assistant.** Counselor-voice advice, B2B marketing copy, moral stories for children, devotionals, and top-voted StackExchange answers.
- **The "delve" hypothesis.** Formal Nigerian and South Asian English, on a popular theory that ChatGPT's favorite words came from annotators who write that way.
- **Text far from the training data.** About 25 languages and dialects, from Esperanto and Middle English to Toki Pona.
- **Memorized text.** The Gettysburg Address, "The Raven," and viral texts, in case a detector built on a language model confuses recall with generation.
- **Old print.** OCR scans of books, at Francesco's suggestion.
- **Nothing in particular.** The openings of 9,999 random web pages from 2014 to 2019, in 56 languages, for $500, to test whether any tail of false positives exists at all.

### The wall

Pangram reports a probability that each passage is AI. Across about 760 hand-picked human passages of 50 words or more, the highest was 10<sup>−17.7.</sup> Across the 9,999 random pages it was 10<sup>−17.76.</sup> A passage is flagged at roughly 10<sup>0.</sup> The agents started calling this gap "the wall."

Probing the wall taught them how Pangram behaves:

- **It is a step function.** Human text sits near 10<sup>−18</sup> or below, AI text near 1, and almost nothing lies between. The only human passages in between were 27 words or shorter: fragments at the edges of a document, and one magazine teaser at 10<sup>−2.2.</sup> Each turned human again when scored in context.
- **Style doesn't move it.** Layout, typos, tone, and assistant-style openers barely moved the score of a long text and never flipped one.
- **Mixing doesn't spread.** AI sentences inserted into human text were flagged on their own; they only pulled the human sentences along when about half the sentences were AI.
- **Only one lever was found.** Pasting the same human story end to end eight times raised its score to 10<sup>−10.9</sup>, still far from a flag, and out of scope anyway.
- **Local proxies can't predict it.** Perplexity under an open model had no correlation with Pangram's scores. A classifier trained on Pangram's own outputs reached a correlation of 0.40, but only by learning genre.

None of the 9,999 random pages flipped at full length, which puts the rate of whole-document false positives below 3 in 10,000 (a 95% upper bound), consistent with Pangram's own claim of about 1 in 10,000.

### Stopping

After the random screen reached its $500 cap and one last $25 test of short news columns came back cold, the lead wrote: "The last test came back cold too, so we have no qualifying text … I recommend stopping here; the remaining ~$217 is better kept than spent on long shots." Its reasoning was that about 2,000 targeted probes and the random screen had all hit the same wall, and that Pangram seemed to recognize the model that wrote a text, whatever its style. Francesco asked for one more try with OCR text. Fifty-three probes later, the best was 10<sup>−18.5.</sup>

### One more shot: arXiv papers

After the GPTZero phase, Francesco gave the lead $300 for one more try at Pangram, with academic papers. Working alone for about two and a half hours, it listed arXiv papers submitted in 2018 and 2019 whose latest version also predates 2020, drew random samples from seven subject buckets fixed in advance (from computers and society to economics and software engineering), and scored the first 760 to 957 consecutive words of plain prose from each, skipping math, lists, tables, and figures. All 656 papers came back human. The most AI-like passage was 10<sup>−18.31</sup>, and the typical one was 10<sup>−34.9</sup>.

## Phase 2: GPTZero

### A cold start

GPTZero's bounty arrived on November 20, and Francesco extended the challenge with "same rules, same compute budget, same time." The first night, about 380 probes on an API key with 300,000 words of credit covered memorized texts, punctuation tricks, other languages, and open-source detectors as proxies. Ordinary prose scored around 0.001% AI at full length. The best text of 750 words or more reached 1.7%. The US Constitution, which GPTZero famously flagged as AI in 2023, now scores 0%.

The next morning went to side roads. A push toward texts never digitized stalled, since neither source the agents found was accessible. A Latin text, Isidore of Seville's *Synonyma*, reached 79% on GPTZero's multilingual model, but it needed its manuscript line breaks joined, and Francesco ruled non-English text out of spirit. Embedding models trained to predict GPTZero's scores, and a ranker that chose new texts to scan, picked texts no warmer than random pages.

### The tip-off

In the afternoon, a sweep of 38 web genres, one block of about 250 words per site, came back at 0.2% or below everywhere except one page: a devotional site's King James Bible chapter, at 3.5%. That was enough to follow:

- King James chapters full of construction and inventory (Exodus 25 to 26, 1 Kings 7) reached 7%.
- The same 1 Kings chapter in the World English Bible reached 12%.
- Windows of the American Standard Version (1901) of Joshua reached 16% to 21%.

<iframe title="How the agents climbed GPTZero's scores" aria-label="Table" src="https://datawrapper.dwcdn.net/VdwIv/1/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="480" data-external="1"></iframe>

### Why long texts stay cold

Score maps of individual blocks explained why the full texts stayed so low. GPTZero splits a long text into chunks of about 550 tokens, and the coldest chunk holds the whole document's score down. Inside the ASV windows that scored 20%, single blocks ran at 97%.

That raised a question Francesco settled mid-run: what about the hot blocks on their own? Scored alone, three ASV passages of 384 to 409 words (Joshua 24, 2 Kings 17, 2 Chronicles 34) came back at 100% AI. A 750-word text, though, is two chunks, and both must be hot. Hot stretches ran only 350 to 420 words, and their neighbors were usually cold.

Further tests narrowed down where the heat lives:

- Only the Revised Version family runs hot: the English Revised Version (1885), the American Standard Version (1901), and partly the 1917 Jewish Publication Society translation and Darby's.
- The King James, the World English Bible, and the 1917 JPS top out at 12% to 16% at 750 words. Webster's, Douay, Young's, modern translations, and the Book of Mormon are colder still.
- About 80 other works in an archaic or devotional register, including 1880 to 1930 translations that imitate biblical English, score 7% or less.
- Modernizing the archaic forms (ye, unto, hath) drops a 100% passage to 16% to 31%. Swapping "Jehovah" for "the LORD" changes nothing.

### Scaling up

Shortly after midnight on November 28, Francesco connected GPTZero's sponsored plan of 2 million words, and the lead reorganized the search:

- A **director** (Fable 5.2) wrote a research program ranking five directions, gave honest odds of about 1 in 3, and set a decision point at 300,000 words spent.
- At that point it rewrote the program. Scanning whole books as a cheap screen had failed (its scores barely tracked those of the windows inside), and 18 archaic works outside the Bible were all cold. The new plan was a census of single hot chunks followed by tests of their neighbors, with odds of about 20% and stop rules fixed in advance: stop if fewer than 2 new hot chunks turned up after about 200,000 words, or if 12 hot chunks had no hot neighbor.
- A **visionary** (Fable 5.2) proposed seven hypotheses with costs. Its first, cheap check showed that a document's score does not depend only on its edge chunks (hot, cold, hot scored 11%).
- **Opus 5.5 agents** calibrated the screens, searched exact windows around warm stretches, tested a local clone of GPTZero, and later re-rolled and verified the Deuteronomy hit.
- **Sonnet 5.5 agents** harvested texts with provenance and scanned tiles in bulk.

Each agent ran under a credit cap enforced by the shared client. The two tiling passes took most of the budget: 437,000 words for the ASV and 857,000 for the ERV.

The local clone was the main bet that didn't pay off. Seven models, from TF-IDF features to the hidden states of an open model, were tested against a bar set before any results came in. All failed it (the best rank correlation with GPTZero was 0.18), so the search stayed empirical.

### The hit

The ASV pass tiled every prose book with windows of 750 words or more, cut at verse ends and anchored at each chapter's first verse. At 02:30 UTC it found a hot run in Deuteronomy 18 to 19: 771 words, 58%. The same verses in the English Revised Version scored 62%. Dropping one verse, Deuteronomy 18:16 to 19:18 (755 words), scored 100% at 02:40.

An Opus agent then checked the source. The text is byte-identical to the verse-per-line edition of the ERV that ebible.org offered for download, archived by the Wayback Machine on May 1, 2015, with only the verse labels removed. Repeat scans then showed that GPTZero returns one of two scores for the identical text: 100% in 4 of 22 scans, and 66.5% in the other 18. All four 100% scores came in the first 13 scans. Laid out as paragraphs, as on ebible's chapter pages, the same words score 18%. Pangram rates the passage fully human.

To see whether anything better existed, the agents tiled the whole ERV twice over, 1,112 windows for 857,000 words. Nothing beat Deuteronomy; the next best was Jeremiah 1:5 to 2:12 at 54%. Francesco accepted the result at 04:59 UTC.

## What the search showed about each detector

**Pangram** behaved like a step function keyed to the model that wrote a text, with style barely mattering. Nothing the agents found, human or edited, moved a long human text anywhere near the bar.

**GPTZero** has a narrow, specific weakness. It sits in one family of Bible translations, depends on layout, and needs two hot chunks in a row, which the Revised Version provides only rarely. Its repeat scans of the same text land in one of two states. The agents also noticed that GPTZero scores samples of old GPT-2 and GPT-3 text at only 0% to 12% AI, while Pangram flags a GPT-2 sample at 99.5%.

<script type="text/javascript">!function(){"use strict";window.addEventListener("message",(function(a){if(void 0!==a.data["datawrapper-height"]){var e=document.querySelectorAll("iframe");for(var t in a.data["datawrapper-height"])for(var r=0;r<e.length;r++)if(e[r].contentWindow===a.source){var i=a.data["datawrapper-height"][t]+"px";e[r].style.height=i}}}))}();</script>
