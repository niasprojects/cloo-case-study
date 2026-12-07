# The hardest part: writing that sounds like a person

*Part 4 of the Cloo case study.*

This was the hardest part of building Cloo, and the part I'm proudest of. Getting the pipeline to produce accurate text took about two weeks. Getting it to produce text a person actually wants to read took longer. Accuracy is a property you can test. Warmth, flow and the feeling that someone smart is walking you through the news are not, so every gain there came from reading real output, naming exactly what was wrong, and turning that into a rule the machines could follow without overcorrecting.

This page tells that story round by round. The constraint behind the whole effort was simple. Cloo's readers are very smart people who are new to AI, and they will close the tab the moment a lesson feels like homework, hype or a legal disclaimer.

## How a writing decision travels

```mermaid
flowchart LR
    R["I read real output<br/>on staging"] --> N["I name what's wrong,<br/>with the exact sentence"]
    N --> G["Rule goes into the<br/>style guide or handbook"]
    G --> P["The guide IS the<br/>writer agents' prompt"]
    P --> C["Free code checks<br/>catch banned patterns"]
    C --> F["Fresh-eyes reader agent<br/>flags where a newcomer gets lost"]
    F --> R
```

Two coding agents built Cloo alongside me. Codex wrote most of the Foundations lessons and Claude Code reviewed them, rewrote the gold examples and wired the rules into the pipeline. Neither made a writing call on its own. Every rule below is one I chose after reading the output, and the repository enforces that. Any change to a prompt, the style guide or the role advice has to show the old and new wording side by side and wait for my approval.

It started before there was any pipeline. On November 8, handing the first specs to Codex, I noticed the app's wording was "quite awkward" and realized the tone I'd been describing in conversation hadn't made it into anything the builder read. By November 18 I was checking every output by hand for whether a newcomer could follow it, and my question about the style guide turned out to be a product question. When a model applies these rules across very different papers, where will it get confused, and how do we make the rules clear enough to work every time? Some of my notes were blunt. On one draft, where a pronoun had lost track of what it pointed to, I wrote back: "who is the it that's returning!!"

One early decision made the rest possible. On November 20, I had the writer agents read the style guide file directly as their instructions, instead of a separate prompt someone would have to keep in sync. From then on, editing the guide was editing the writer.

## Round 1: the first real brief read like a press release with footnotes

On November 21, the pipeline produced its first fully checked story, on Google's Gemini 4 Neon launch. Every sentence was supported by the source. It was also, in my words at the time, so bad. Here is how it opened:

> **Which of Gemini 4 Neon's benchmark wins has anyone outside Google confirmed?**
>
> In its announcement of Gemini 4 Neon, Google lists rankings and scores on many named tests. Before asking which results hold up, it helps to see who is speaking. Every result below comes from that announcement, so each one is a claim Google makes about its own model.

The problems were specific. The headline was a question nobody was asking. The story never said what Neon was. It dumped eight benchmark names with no explanation of any of them, said "Google reports" in nearly every sentence, and narrated its own process ("the checked passages contain no result published by an outside evaluator"). The quiz felt like a gotcha rather than something that left you smarter.

I set a north star for the rewrite, which was that every line should sound like a sharp colleague walking you through the news. It shouldn't sound like someone working through a rulebook. Then I turned each complaint into a rule that applies to every kind of story, including launches. The headline states the news, the story says what something is before using it, it picks a few results and explains them instead of dumping a list, it gives credit and caveats once instead of everywhere, and it never narrates its own process.

The rewrite opened like this:

> **Google's new Gemini 4 Neon aims for near-top results at a lower price**
>
> Google has released Gemini 4 Neon, a new model in its Gemini family. Google's pitch is that Neon comes close to the best models on coding, office and science work, while being cheaper and faster.

It then explained what a leaderboard is, in one plain sentence, before using one. That paragraph became the seed of a full Foundations lesson on reading benchmarks and leaderboards, because I realized that skill was exactly what readers were missing.

The bad version, I realized, came from an earlier, reasonable rule ("teach a launch as the company's own claims"). Applied by a machine with no sense of proportion, a good rule became a hedge in every sentence. Rules for writing need a limit built in, which is why "one caveat per story" is as important as "include a caveat."

## Round 2: small things a reader feels but cannot name

Later that day I read the next batch and caught a set of subtler problems, like openings that teased instead of naming the real question, detours with no way back, examples that said "today" in a lesson meant to last, and tenses that wandered inside a story about a dated event. Each went into the guide as its own rule. None of them would show up in a test, and every one of them made a reader work harder without knowing why.

I also learned that I prefer flowing prose that makes you want to keep reading over numbered lists, even when a list would be tidier.

## Round 3: accurate lessons that did not flow

Foundations is Cloo's library of the basics (what a weight is, what a context window is, how agents fail), kept current over time. I set the bar for it on November 21: it should read like the passionate professor people fight to get into, teaching very smart graduates who are new to AI. Assume no prior knowledge but give real depth and rigor. No babying, no unexplained jargon (a lesson that drops "pass@1" without saying what it means fails), and nothing a source doesn't support. Sources had to be first-hand, meaning original papers, the labs' own writing, researchers and the leaderboards' own pages, never news summaries. Codex wrote the first batch from original papers and lab documentation. Every fact checked out. But reading them, I could feel the seams. Each paragraph satisfied a rule, and the reader was left to connect them.

Claude Code rewrote one lesson, Weights, as a gold example and put it next to the original draft so the difference was visible. I accepted that version, and the rule it demonstrated became a section of the writing handbook, that every sentence earns the next one.

To catch what I would otherwise catch by hand, we added a newcomer read. A separate model, which isn't the writer, reads each lesson as a very smart graduate with no AI background and marks every spot where it would get lost or stop to reread. The writer gets one pass to fix those notes, then whatever is left comes to me. I capped it at one rerun on purpose. A loop of machines polishing for each other costs money and drifts toward bland.

The review notes to Codex over the next day show how granular this got. The lesson on prompting cited a 2023 Stanford study called "Lost in the Middle" but never said its actual finding, which was that models used information best when it sat at the beginning or end of their input, and worst in the middle. That one sentence is the memorable idea of the whole lesson, and it was missing. Other notes cut disclaimers that "show the machinery," asked for a source to be named in full once and then just called "the study," and moved a dense percentage out of an opening where it was the first thing a reader saw.

## Round 4: "which human talks like this"

On November 23 I read the revised Weights lesson and asked that question. The prose was choppy, with short one-fact sentences in a row that were each technically clear and never connected. The cause turned out to be our own checks. A code rule warned whenever a sentence ran over 15 words, and the handbook prescribed a fixed order of sections. The writer was obeying both, and the result read like a checklist.

So I removed sentence length limits from lesson prose (headlines and interface text keep theirs), dropped the fixed section order, and set a new rule to write each lesson as one connected explanation, the way a person would say it out loud, then cut it into parts. Curiosity questions are allowed only when the very next paragraph answers them, never as hooks.

That same day I made several decisions about what a lesson has to do, beyond how it sounds. The one I care most about is that every "why" gets answered inside the lesson, so the reader isn't left wondering. The one readers notice first is that quick checks ask you to apply the idea to a new situation, never to recall what the text said, or as I put it, "not like an SAT reading question where it's what did Bob tell Selena." Every part also ends with a short recap and a small diagram, drawn as a hand sketch in the browser so it feels human and costs nothing to generate.

## Round 5: the right example, and the right level

The Weights lesson originally taught with a car whose fuel efficiency is predicted from its weight, from Google's machine learning course. It was correct, sourced and dry. I asked for the example to be judged properly instead of picked by taste, so we compared several candidates against what a reader already has a feel for and how naturally each one leads to how ChatGPT works.

A house price won. People already reason in "price per square foot," which is a weight, and "older houses sell for less" is a negative weight. The car moved to Go deeper, where its real numbers still help.

The bigger decisions from this round were about who the lessons are for. I pitched everything at a smart intermediate reader. That means no explaining what OpenAI is, but real depth on the ideas. That let me remove the "how familiar are you with AI" question from setup entirely, because one well-pitched lesson with optional depth beats three versions of every lesson. And because my biggest fear was an expert reading a simplification and calling it wrong, every lesson now gets a reread for expert accuracy. Simple has to stay true.

## Round 6: respecting the reader's time and the field's people

The last rounds were about trust. Every lesson's main read is capped at 8.5 minutes and shows its reading time up front. Lessons name the people who shaped an idea (researchers like Andrej Karpathy, lab leaders like Demis Hassabis) where it helps, with a "learn more" spot, because knowing who the field's teachers are is part of learning the field. And no lesson can change silently. Every revision carries a note, and readers see what changed since they last read it.

## Round 7: "live love laugh generic"

On November 28 I replaced the original role list with five cards built around what people actually do with AI, and every lesson got a note for each card. The first version of those notes read fine sentence by sentence and said nothing. My verdict on one of them: "this is so live love laugh generic." Lines like "this matters for your work" or "this could change something real" sound like a machine filling space.

So I banned the whole family of importance filler everywhere, like "matters," "things that matter," "change something real." A code check now blocks it before any reader sees it. The rewrite required every note to open on one real scene from that person's week, to give a concrete example for each kind of reader on the card, and to hand the reader a named tool they can reuse, shown in the app as "Your toolkit."

The rewritten notes went live on all twelve lessons the next morning.

## Round 8: don't dumb it down, don't leave anyone behind

The last round was about pitch. Headlines and the one-line summaries readers see first now have to explain any new or specialized term on their own, right there in the line, because a reader skimming Today may never open the story. But I drew a firm line the other way too: "we don't wanna dumb down, people know what an AI agent is." Common terms (AI agent, AI model, chatbot) stay plain. Narrower ones get explained in passing, like "GDN-2, an AI model design that keeps a fixed-size memory as it reads."

Two format changes came from the same round. Every story now gets a short, inviting title with the real news headline underneath, because a good hook and a precise headline are different jobs. And jargon is marked with a thin pencil underline, at most two per paragraph and only on first use, with the meaning as a note under the paragraph instead of a pop-up. Everyday words stay unmarked.

## Round 9: pictures only when they explain, notes only when they're useful

In December I let stories carry a picture or a worked equation, the same way lessons do. The rule I set was restraint. A process diagram has to make a mechanism clearer, and an equation has to show a relationship, like how memory use grows with the length of what a model reads. If a picture would just decorate the story, it doesn't get one, so most stories won't have any. Numbers in a picture have to come from a checked claim, or be clearly labeled as an example and checked by hand.

I held the "For your work" notes to the same standard. A note only appears when there's a real decision to make. The difference I kept pointing at was this. A generic note says "PMs should keep an eye on this." A useful one says "If your product has this constraint, test this change against what you have now before you switch." The first one fills space. The second one is something a PM could bring to a meeting.

## What this taught me about building with AI

The first lesson was that a rule each sentence can satisfy on its own produces checklist prose. Adding more rules didn't fix it. One rule about connection did.

The second was that every correction can overcorrect. "Credit the company" turned into a hedge in every line. Building limits into the rules, like "once," "one" and "at most," turned out to be as important as the rules.

Showing beat explaining. One gold example placed next to a rejected draft taught the writer more than pages of instructions did. It also helped to keep the editor and the writer separate, because a fresh reader with no stake in the draft catches what the writer can't.

Left alone, models write sentences that are true and empty. Banning specific filler phrases in code worked much better than asking for "specific" writing.

And most writing problems were cheaper to fix in the guide and one example than by paying to regenerate a batch. That kept the cost rule intact without lowering the bar.

---

*Next up is [the reader app](05-reader-app.md).*
