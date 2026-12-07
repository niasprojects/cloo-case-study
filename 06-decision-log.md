# Decision log

*Part 6 of the Cloo case study.*

Every decision here is mine. The coding agents proposed options, built them and pushed back when something wouldn't work, but the calls on product, writing, ranking, roles and how the agents behave were mine, and the repository is set up so they can't change without my sign-off. Dates are 2026.

## Product and positioning

| When | Decision | The constraint behind it | What I gave up |
| --- | --- | --- | --- |
| Nov 5 | Personalize by what you do with AI, not just a job title. "PM" alone is far too broad. | A consumer PM, an agent-platform PM and an infrastructure PM need different things from the same story. | Simplicity of one feed for everyone. |
| Nov 5 | No information overload, no FOMO. Up to five stories a day, never forced to fill a number, and the brief uses the last seven days. | Readers should get better at their jobs, not more anxious. | Coverage. Some good stories don't make it. |
| Nov 5 | Terms expand in place when tapped, instead of sending you to a glossary. | Readers shouldn't have to leave the sentence to understand it. | Simpler text rendering. |
| Nov 12 | Web app first, mobile later. | Ship faster, test with real readers, avoid app store costs. | The native iPhone experience the first spec called for. |
| Nov 12 | The core promise is depth against hype: stay current without living on X. | AI X is loud and buzzword-heavy. People need understanding, not more takes. | Speed. Cloo is never first with a story. |
| Nov 12 | Roll out to trusted contacts first, no building in public on LinkedIn. | I'd rather learn from real readers quietly than perform progress. | Early audience growth. |
| Nov 20 | Free beta means free, not lower quality. | Early readers deserve the real product. | Early revenue. |
| Nov 21 | Role lenses are what sets Cloo apart. Every role reads each story through the eyes of an expert in that field. | Facts are easy to copy. Judgment for a specific job isn't. | Cost and complexity, solved by riding on an existing call. |
| Nov 21 | Researchers fold into the Engineer view, and later get no card at all. | Researchers already have the knowledge. Cloo shares it with everyone else. | A natural early-adopter audience. |
| Nov 24 | Remove the "how much do you know about AI" question. One intermediate lesson with optional depth. | Three versions of every lesson would triple cost and dilute quality. | Hand-holding for complete beginners. |
| Nov 25 | No silent changes. Every revision has a note, and readers see what changed. | Trust. A lesson that quietly shifts is worse than one that's out of date. | Freedom to tweak wording quietly. |
| Nov 28 | Five role cards plus Generalist, built around what people do with AI. No follow-up questions. | One question at setup. Every extra question is a reason to leave. | Finer targeting. |
| Nov 29 | Never miss what the field is talking about. Big stories skip the ranking cutoff. | The brief's whole job is to tell you what everyone is discussing. | Some purity: a story can lead from one trusted news report, clearly labeled, until the original is collected. |

| Dec 1 | Research before general news. A story has to teach something you could use at work. | Busy people don't need more headlines. | Coverage of big news that isn't useful. |
| Dec 6 | Go deep on product readers first, and mark the other jobs coming soon. | One great note beats six that are fine. | Breadth at launch. |
| Dec 6 | Redesign to be as simple as possible, and stop adding new places. | The app was starting to feel generated. | Some features I liked, like a separate research tab. |
| Dec 7 | Pictures and equations in stories only when they explain the idea, and every number in them must be checked. | A picture that doesn't help is decoration. | Most stories have none. |
| Dec 7 | On quiet days Today orders agents, then models, then frontier research. | That's what readers come to Cloo to understand. | Some market and policy news sits lower. |

## Writing and teaching

| When | Decision | The constraint behind it | What I gave up |
| --- | --- | --- | --- |
| Nov 5 | Friendly teacher voice. No em dashes, no AI jargon. | Readers are smart, busy and new to AI. | A more "authoritative" tone. |
| Nov 20 | The style guide is the writer's prompt, word for word. | My feedback kept getting lost between chat and code. | Flexibility to tune prompts separately. |
| Nov 21 | Write like a sharp colleague walking you through the news. Headlines state the news, never questions. Say what a thing is before using it. Credit once, one caveat per story. Never show the machinery. | The first real brief was accurate and unreadable. | Defensive hedging in every sentence. |
| Nov 21 | Foundations quality bar: the passionate professor people fight to get into, for very smart graduates new to AI. First-hand sources only. | Foundations is what makes Cloo worth coming back to. | Speed of writing the library. |
| Nov 21 | Foundations never go stale. Every lesson has a re-check timer, with a free re-read of sources first. | Basics in AI change too. | Some ongoing cost. |
| Nov 23 | One connected explanation, not a checklist. No sentence-length limits in lesson prose, no fixed section order. | Our own rules were producing choppy prose. | Easy-to-check structure. |
| Nov 23 | Quick checks apply the idea to a new situation. Never arithmetic, never "what did the text say." | Quizzes should build lasting skill, not test reading. | Easy-to-write questions. |
| Nov 23 | Every part ends with a recap and a hand-drawn-style diagram, drawn from data at no cost. | Visual learners, zero image budget. | Custom illustrations. |
| Nov 24 | Example first, plain idea before the term, relatable examples (house prices over car mileage). | The reader should feel "I already think like this." | Textbook-standard examples. |
| Nov 25 | 8.5-minute cap, reading time always shown, and name the field's greats. | Respect the reader's time, and help them learn who to follow. | Some depth in the main read (it moves to Go deeper). |
| Nov 29 | Ban importance filler ("matters," "change something real"), enforced in code. | Generic lines sound machine-made and say nothing. | Nothing. |
| Nov 29 | Explain every new term right in the headline, but don't dumb down common ones like "AI agent." | Skimmers may never open the story. Experts shouldn't feel talked down to. | Shorter headlines. |

## Agents and system design

| When | Decision | The constraint behind it | What I gave up |
| --- | --- | --- | --- |
| Nov 6 | Agents are provider-neutral. One setting switches every agent between Anthropic and OpenAI. | I couldn't afford to depend on one company's prices or keep two subscriptions forever. | Provider-specific tricks. |
| Nov 6 | Agents never touch the database or the web. They return structured data, and code saves it. | Safety and predictability. | Agent autonomy. |
| Nov 19 | Ranking is code, not a model, based on what's most talked about across research, product, news and X (through headlines). | Ranking runs constantly, so it must be free and explainable. | Nuanced model judgment at the ranking stage. |
| Nov 19 | A gist check: the final read confirms the story's main point was reported correctly. | Every sentence can be true while the story misses the point. | One more paid read per story. |
| Nov 20 | Agents work like a relay. A fix by one agent must never be lost by the next. | Early runs lost good repairs between steps. | Simpler pipeline code. |
| Nov 20 | The Checker cuts a failing sentence instead of holding the story. | One weak line was stopping whole stories. | Some sentences readers would have liked. |
| Nov 20 | Triage accepts major launches as the company's own claims, clearly attributed. | Big launches are what people talk about, even before anyone outside has tested them. | Waiting for independent confirmation. |
| Nov 29 | Fix, don't drop. Hot stories get two repair passes, and held top stories surface for a two-minute look. | The brief's heart is the big story. | A bit more cost per hard story. |
| Nov 29 | Full papers read privately for checking, only where robots.txt allows. Readers see at most a sentence or two quoted. | Check thoroughly while respecting publishers' rules. | Papers from sites that disallow it. |
| Nov 29 | Autopilot. The brief publishes itself at 6:00, and no daily hand steps. | A brief that needs me every morning eventually doesn't go out. | Approving every brief by hand. |

## Money

| When | Decision | The constraint behind it | What I gave up |
| --- | --- | --- | --- |
| Nov 6 | As free as possible. No more debt. | Self-funded. | Paid tools and data. |
| Nov 6 | X stays off until Cloo earns money. No scraping. | Its API costs money per post, and scraping breaks the rules. | The fastest signal in AI. |
| Nov 6 | If a brief isn't approved by 6:00, publish only the stories that passed checking (later replaced by full autopilot). | Readers get a brief every morning, and only checked content goes out. | Stories still being fixed. |
| Nov 7 | Plan a Pro tier at about $10 a month, tested after the free beta. | Accessible to individuals, enough to run a solo business. | Higher price per customer. |
| Nov 21 | 30 to 40 cents a story without lowering quality, and no paying for wasted calls. | The first stories cost about a dollar each. | Using the top model everywhere. |
| Nov 29 | About $100 a month for all AI calls, enforced by caps, not by me checking bills daily. | Self-funded, and no daily hand steps. | Room for unplanned experiments. |
| Dec 4 | A daily allowance paced from the month, every call counted at its worst case, and paid answers always saved first. | A monthly cap alone let a few busy days use most of the month. | Fewer new stories a day in December. |
| Dec 6 | Three stories at most, and quiet days fill with the best of the week. | The budget covers one or two new stories a day. | A bigger daily brief. |
| Dec 7 | Test writing stories in a nightly Claude session, with the paid writer as backup, and compare both before relying on either. | Writing was most of the API cost. | Speed. It needs a fair comparison first. |
| Dec 7 | Judge stories on evidence, significance, attention, role relevance and timeliness separately, instead of one usefulness score. | The usefulness gate could hold back important research. | A single simple number. |

## Ownership

| When | Decision | The constraint behind it |
| --- | --- | --- |
| Nov 20 | All decisions on writing, the reader's experience, and how agents run, rank, write and edit stay with me. I have to understand which tools each agent uses and what each one is given. | It's my product and my name on it. Coding agents are fast and confident, and without this rule they'd quietly make product calls. |
