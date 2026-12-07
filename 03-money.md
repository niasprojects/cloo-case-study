# Working with a small budget

*Part 3 of the Cloo case study.*

I built Cloo with my own money, and early on I made a plain rule for myself, which was no more debt. I wanted Cloo to be a profitable solo business, and that starts with not spending money it hasn't earned. That rule shaped the architecture as much as any product idea did.

## The constraints I set

| Constraint | The number |
| --- | --- |
| All AI calls, every month | about $100, with a hard limit on the provider account behind it |
| Cost of one published story | target 30 to 40 cents, down from about a dollar |
| Testing allowance on the test copy | started at $5, raised to $15, then $40 for the first fresh brief |
| Hosting, database, scheduling, email | free or entry tiers |
| Paid data (X's API, paid search) | none until Cloo earns money |
| Paid monitoring tools | none for the beta |

## The moment cost became real

On November 21, after the first full test runs, I added up what I'd spent on AI calls since November 12: $9.47 across 93 calls, and not one article a reader could see yet. One clean story had cost about 84 cents, and a single writing pass on another cost about a dollar. At three stories a day that's around $90 a month for writing alone, before Foundations or anything else.

I didn't want to cut quality to fix that. I asked for the cost to come down without touching what readers get, and I set a second rule, which was no paying for wasted calls. Fix the writing by hand or with free checks first, then pay for a rerun only when it's needed.

## Designing spend controls after a budget miss

In early December the account limit did its job. Spending from December 1 to 3 reached the $75 limit on the AI account, the provider stopped taking calls, and no money went past it. The cost was one morning without a brief, on December 4.

I traced where the money went. About 29% of it came from one step, the Connector, which links each new claim to earlier claims and lessons. It was being sent whole papers, around 300,000 tokens a call, when it only needed the passage around each claim. The other gap was pacing. There was a monthly cap but nothing per day, so a busy few days could use most of the month.

I put four controls in place. The Connector now gets about 600 characters around each passage instead of the whole source. Each day gets an allowance paced from what's left in the month, so no single day can use more than its share. Every paid call is counted at its worst case before it starts, so a story can't pass $1.50 and a day can't pass its allowance. And an answer Cloo has already paid for is saved before any check runs on it, so a failed check never means paying twice.

I asked Codex to review the controls as an outside engineer before they shipped. It found one more way a call could start near the end of a day's allowance and go over it, and that was fixed before merging.

The result is that spending now follows a plan set at the start of each day.

## An experiment in where the writing runs

The controls kept spending inside the plan, but writing and reviewing was still most of the API cost, roughly $1 to $2.40 a story. So I'm testing a different setup. A scheduled Claude session drafts stories overnight on a plan I already pay for, gets the same input as the paid writer, and has to pass the same checks in code. The paid writer stays as a backup.

I'm careful about what that does and doesn't prove. It can lower what I pay per call, but it isn't free, it has limits on how much it can do, and it has to run reliably every night. Passing the same code checks also doesn't mean the writing is equally good. So I'm comparing both setups on the same saved inputs before relying on either, and I'll only report a cost or quality result once I have one.

## How the cost came down

The biggest change was using the expensive model only where it earns its price. Claude Opus writes, edits and does the final read. Sonnet and Haiku, which cost a fraction as much, do the narrower jobs like pulling out claims, checking them and deciding what's worth teaching.

The second was timing. Writing that starts between 6 PM and 3 AM goes through Anthropic's batch queue, which is half price and comes back within hours. The brief isn't due until 6:00, so overnight is when the writing happens anyway.

The rest were smaller. Repair rounds are capped, and the final reader's notes go back to the Editor once instead of agents polishing each other in a loop. The long, fixed part of each prompt (the style guide) is cached so repeat calls don't pay for it again. Number checks, banned phrases, quote matching and copy rules all run in code before a model sees anything. When a Foundations lesson is due for a re-check, code re-reads its sources first, so a lesson that hasn't changed costs nothing to keep current. And the role notes come out of a call the Drafter was already making, instead of one extra call per role.

## Guardrails so a bug can't spend the budget

Every AI call goes through one gateway that reserves the worst-case cost before the call and records the real cost after. On top of that, the database has a monthly limit, a separate testing allowance and an on/off switch for paid steps, and the provider account has its own hard limit. If a step overspends its reservation, paid steps switch themselves off.

The guardrails had to respect the "no daily hand steps" rule too. I'd added a daily "confirm the bills look right" step to protect the budget, then realized it could stop the brief if I didn't click it. I removed it and kept the caps.

## Even free tiers have budgets

The scheduler's free plan allows 50,000 job runs a month. On launch day it was at 47,000, because a job that checked for new writing every 10 minutes spent several steps each time even when there was nothing to do. The fix was to have idle runs end before doing any work. Upgrading would have taken a real bite out of a $100 budget, and the fix took an afternoon.

## Things I chose not to pay for

The biggest one is X's API. At about half a cent per post read, following around 30 accounts would cost $20 to $25 a month, and following the replies on a couple of threads a day would add about $50 more. There are cheaper unofficial sellers, but they scrape, and I ruled that out. Cloo reads public roundups of what people on X are discussing instead.

I also skipped Apple sign-in, which needs a $99 a year developer account and can wait for the iPhone app, and paid monitoring tools. For the beta, a morning health email and the editor page are enough.

## The business I'm aiming for

I want Cloo to make good, honest money as a solo business. The beta is free to invited readers, and it gets the same care a paid plan would. Later I plan to test a Pro plan at about $10 a month for more pathways and personal "changed since you read it" tracking. I picked $10 over $5 because at $5 I'd need twice the customers, and the support load that comes with them, to earn the same.

---

*Next up is the hardest part, [writing that sounds like a person](04-writing.md).*
