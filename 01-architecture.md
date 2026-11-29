# Architecture

*Part 1 of the Cloo case study.*

I wanted Cloo to run like a newsroom that never sleeps and never needs me to press a button: read the field all day, decide what's worth teaching, write and check it overnight, and publish at 6:00 every morning. This page shows the pieces and how they fit.

## The whole system on one page

```mermaid
flowchart LR
    subgraph Sources["What Cloo reads (free sources only)"]
        A1["AI labs and companies:<br/>blogs, releases, site maps"]
        A2["Researchers I chose"]
        A3["Paper sites"]
        A4["Community, press,<br/>newsletters, podcasts"]
    end

    subgraph Clock["Inngest: the clock"]
        B1["Collect<br/>every 15 min"]
        B2["Rank<br/>every 2 hours"]
        B3["Write and check<br/>every 10 min"]
        B4["Miss check<br/>5:00 AM ET"]
        B5["Publish<br/>6:00 AM ET"]
        B6["Keep lessons current<br/>hourly"]
    end

    subgraph DB["Supabase: the database"]
        C1[("Snapshots<br/>titles, links, dates")]
        C2[("Stories and<br/>checked claims")]
        C3[("Published briefs<br/>and lessons")]
        C4[("Spend ledger")]
        C5[("Readers, roles,<br/>progress")]
    end

    Web["Vercel: readcloo.com"]
    LLM["Claude models<br/>(OpenAI as fallback)"]

    Sources --> B1 --> C1 --> B2 --> C2
    C2 --> B3 <--> LLM
    B3 --> C2
    B3 -.-> C4
    B4 -.->|"big stories Cloo lacks"| B2
    C2 --> B5 --> C3 --> Web
    B6 <--> LLM
    B6 --> C3
    Web <--> C5
```

## The pieces

**Inngest** is the clock. It wakes each job on a schedule and, if a job fails halfway, retries it from the last finished step instead of starting over. When a step costs money, that means a retry never pays twice for work already done.

**Supabase** is the database, and more than storage. The publishing rules live inside it. Publishing a brief is a single database transaction that refuses outright if any story cites a claim that wasn't checked, or has no active, rights-checked original source. Either the whole edition goes out clean or nothing does. Every table has access rules, so a reader can only ever see published content and their own data.

**Vercel** hosts the reader app at readcloo.com, built with Next.js. It works on desktop, phone browsers and in-app browsers (the ones that open when you tap a link inside another app), because that's where people will meet Cloo first.

**The models.** Every AI call goes through one gateway file. It logs tokens and cost, reserves the worst-case cost before a call, and records the real cost after. Which model runs which agent lives in one settings file, and one switch moves every agent from Anthropic's models to OpenAI's. I didn't want Cloo to depend on one provider's prices or outages.

## Data: what's kept and what isn't

Cloo stores titles, links, dates and short excerpts of what it reads, never whole articles. For fact-checking it can read a paper's full text privately, but only where the site's robots.txt allows it, and readers see Cloo's own explanation with a sentence or two of quotation at most.

Every published story and lesson keeps its versions. Nothing changes silently: a revision needs a note, and a reader who already read a lesson sees what changed since.

## The daily rhythm

| When (Eastern) | What happens | AI? |
| --- | --- | --- |
| All day, every 15 minutes | Collect new items from sources | No |
| All day, every 2 hours | Rank what the field is talking about | No |
| Whenever a story is ready | Write and check it (half-price batch queue from 6 PM to 3 AM) | Yes |
| Hourly | Re-check Foundations lessons whose timers ran out | Only if a source changed |
| 5:00 AM | Miss check against outside lists | No |
| 6:00 AM | Publish the brief | No |
| 6:40 AM | Health email | No |

Collecting and ranking run all day. Writing runs whenever a story is ready, and in the evening and overnight it goes through a half-price batch queue. At 5:00 the miss check compares Cloo's picks against what the rest of the field is talking about. At 6:00 the brief publishes itself: up to five checked stories from the last seven days, most talked about first. At 6:40 a health email confirms that the brief, the miss check and collection all saved.

## Running it without me

I made a rule while getting ready to launch: **no daily hand steps.** If something needs a person every morning, eventually the brief doesn't go out. That rule changed several designs:

Publishing became automatic. Early on I approved each brief by hand, with a fallback that published only fully checked stories if I hadn't approved by 6:00. At launch I switched to fully automatic publishing, with an off switch.

Nothing important is allowed to wait silently. If a top story is still held after its repair passes, it shows up at the top of the editor page as "Needs a 2-minute look," with the problem highlighted, so I can fix it or skip it.

Database changes ship themselves now. Merging code applies them to the live site and checks them every morning. I set that up after finding the live site had quietly missed 23 database changes that only existed on the test copy.

And I removed a daily cost confirmation I'd added myself. It was there to protect the budget, but if I forgot to click it, the brief wouldn't go out. The monthly caps protect the budget without that risk.

## Two copies: staging and production

**Staging** is a private test copy with its own database. New pipeline changes run there first, against real sources, on a small spending allowance (it started at $5, then $15, then $40 for the first fresh brief). **Production** is readcloo.com. Paid AI calls and publishing are switched on there deliberately, and spending counts against the monthly cap.

## Rules every builder follows

These live in the repository's instructions, so they hold whichever coding agent builds the next feature.

Agents never write to the database. They return data, and code saves it. Every agent's output is checked against a strict format, and anything malformed is held instead of guessed at. Source text goes into prompts inside marked tags, as data and never as instructions, so a web page can't talk an agent into doing something else. Every model call goes through the one gateway, every database change is a new file with its own access rules, and there are no secrets in the code. Keys live in the hosting settings.

---

*Next: [agents and models](02-agents-and-models.md).*
