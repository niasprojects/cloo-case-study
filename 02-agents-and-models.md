# Agents and models

*Part 2 of the Cloo case study.*

## Plain code where a rule can be written down, a model only where it can't

This was the most important design call in the system. Models are slow, cost money, and can be wrong in ways that are hard to spot. Code is free, fast and does the same thing every time. So I drew the line on purpose. If I could write the rule down, code does it. A model is used only where the job needs judgment or language, and then on the cheapest model that does the job well.

| Step | Done by | Why |
| --- | --- | --- |
| Collect new items from ~200 sources | Code | Fetching and reading feeds is mechanical. |
| Spot new labs nobody follows yet | Code | Counting independent mentions of an unknown name is a rule. A person approves before a new source is added. |
| Rank what the field is talking about | Code | Attention can be counted: how many outlets, researchers and communities discuss the same work. In code, ranking is free, explainable, and can't be talked into anything by a clever headline. |
| Triage: is this worth teaching, and what's the question? | Smallest model (Claude Haiku) | Needs judgment, but a narrow one. |
| Extractor: pull out checkable claims, each with its exact quote | Mid model (Claude Sonnet) | Needs careful reading. Code then confirms every quote appears word for word in the source. |
| Connector: link claims to Foundations lessons and earlier claims | Mid model | Needs to understand how ideas relate. |
| Checker: is each claim supported by its quote? | Mid model, high effort | Needs judgment. Number and absolute-word checks run in code first, for free. |
| Drafter: write the lesson, and score how relevant it is to each role | Top model (Claude Opus) | The hardest language job. The same call scores relevance for each role card, at no extra cost. |
| Editor: repair what the checks flagged | Top model | Fixes wording without losing what was checked. |
| Sentence trace: does every sentence match a checked claim? | Mid model plus code | |
| Read-through: fresh eyes on flow, voice, numbers and the main point | Top model | Judges the whole lesson as a reader would. |
| Newcomer read (Foundations only): where would a smart beginner get lost? | Top model | A separate reader, not the writer, marks every place it would stop or reread. |
| Publish, the miss check, the health email | Code | Rules. |

Every agent gets one structured object in and must return one structured object that fits a strict schema. Agents never browse, never call tools and never touch the database. Agents and prompts are documented in one map in the repository, with each agent's job, model, inputs, outputs and the code checks that run after it, so I always knew what each agent was given and what it was allowed to do.

In December I started testing a second way to run the writing and review steps, a scheduled Claude session overnight with the paid path as backup. It gets the same structured input and has to pass the same code checks. I haven't switched over for good, because passing the code checks isn't the same as writing as well, and I'm comparing the two first.

## How one story moves through

```mermaid
flowchart TD
    S["Collect · code"] --> R["Rank · code"]
    R --> T["Triage · Haiku"]
    T -->|"not worth teaching"| X1["Dropped, with a reason"]
    T --> E["Extractor · Sonnet"]
    E --> C["Connector · Sonnet"]
    C --> K["Checker · Sonnet"]
    K -->|"unsupported sentence"| CUT["That sentence is cut.<br/>The story continues."]
    K --> D["Drafter · Opus"]
    D --> ED["Editor · Opus"]
    ED --> TR["Sentence trace"]
    TR --> RT["Read-through · Opus"]
    RT -->|"notes, up to two rewrites"| ED
    RT --> P["6:00 AM: publish · database rules"]
    RT -->|"top story still held"| H["'Needs a 2-minute look'<br/>on the editor page"]
```

I thought of the agents as a relay team. Each one hands its baton to the next, and a fix made by one agent must never be lost by the next. Two more rules came from watching real runs. Early on, one unsupported sentence could stop a whole story, so now the Checker cuts the failing sentence and the rest goes on. And the read-through's notes go back to the Editor for a rewrite instead of into a loop of agents polishing each other's work, because loops cost money and slowly make the writing blander.

## What Cloo reads

Cloo reads about 200 sources I chose, including AI labs and companies, individual researchers, paper sites, and a few pages it watches for changes, like pricing pages. Community sites, tech outlets, newsletters and podcasts count only as signals of attention, never as evidence. A story needs an original source (the paper, the lab's own post, the release) to be picked, because Cloo teaches from the evidence itself. Coverage of coverage doesn't count.

X is off. Its official API charges per post read, and I ruled out scraping it. I'd rather have Cloo learn from what people on X are discussing through public roundups than pay for, or break the rules for, the raw feed.

## Never miss the story everyone is talking about

Two days before launch, a test showed that a major story the whole field was discussing never made Cloo's list. Three things had gone wrong. The collector wasn't running on a schedule, podcasts were outscoring news in the ranking, and a story with only press coverage couldn't be picked at all. I made a rule that the brief has to lead with what the field is most talking about. It became four changes.

Cloo now checks its picks against several free outside lists of what the field is reading, which I call referees. A story the referees agree is big skips the ranking cutoff, even if Cloo hasn't collected the original yet. If the original can't be collected yet, Cloo can write from one trusted news report, clearly labeled ("Reuters reported that..."). A big story that fails a check gets up to two repair passes, and if a sentence still fails, that sentence goes and the story stays. Finally, nothing vanishes quietly. At 5:00 AM the miss check lists any big story Cloo still lacks, and held top stories wait on the editor page for a two-minute look.

## Role lenses inside the pipeline

Role relevance isn't a separate system. The Drafter already reads a playbook for each role card, written to the standard of someone at the top of that field, and writes a note for each card in the same call. It also scores how relevant the story is to each card. On Today, a reader's stories are ordered by that score. Stories with no relevance to a card are hidden, and a Generalist or signed-out reader sees the industry-wide order. It cost nothing extra, because it rides on a call the pipeline was already making.

## Keeping Foundations current

Every Foundations lesson has a timer, shorter for fast-moving topics. When a timer runs out, code re-reads the lesson's founding sources first, for free. Only if something actually changed does the paid revision chain run, and the reader sees a note saying what changed.

---

*Next up is [working with a small budget](03-money.md).*
