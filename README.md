# Cloo

I'm Parnia, a product manager working on agentic chatbots at a bank. I built Cloo on the side, and this is the story of why, how, and the calls I made along the way.

Cloo is a daily AI brief and a library of short lessons for people who work near AI and want to actually understand it. It went live at [readcloo.com](https://readcloo.com) on November 29, 2026. The tagline on the home page says it best. Stay current on AI without living on X.

![Cloo's home page](screens/desktop-home.png)

## Why I think it's worth opening every morning

Almost every job touches AI now, and almost everyone in those jobs is expected to keep up. The questions I've been asked myself, in interviews and at work, sound simple and are hard to answer well. "How do you keep up with AI research?" "What's the latest paper you've read that interested you?" "Which model would you use for what?" "How would you go about designing an agentic system?"

I'm not the only one hearing them. PM candidates at Sierra, an AI agent company, have [reported being asked](https://www.aced.io/questions/5868/how-you-keep-current-with-ai) "How do you keep up with the evolving landscape of artificial intelligence news?" And most people feel behind. In a [2026 Henley Business School survey](https://www.henley.ac.uk/news/2026/new-survey-finds-ai-acceptance-on-the-rise-but-workers-remain-overwhelmed-and-unsupported) of 2,900 UK workers, 61% said they can't keep up with the pace of change. In a [Resume Now survey](https://www.cpapracticeadvisor.com/2026/08/25/43-of-workers-say-their-ai-skills-are-behind-what-they-need-to-stay-competitive/189079/) of more than 1,000 US workers the same year, 43% said their AI skills are behind what they need to stay competitive.

There's no shortage of good material. YouTube has great explainers, there are newsletters and podcasts I'd recommend to anyone, and the labs write clearly about their own work. The trouble is that it all comes in pieces. One video explains how a model works, a newsletter covers this week's launch, a thread argues about what it means, and you're left to connect them yourself, between meetings. Most of it you watch once and forget by Friday. And very little of it tells you what to do with it in your own job.

Cloo is built for the 61% who feel they can't keep up, and the 43% who feel their skills are falling behind. They don't need more content. So the question I kept asking was why they would open Cloo instead of all of that. My answer is that Cloo puts it in order for you. It tells one connected story, from today's news down to the ideas underneath it, and it's designed so you remember what you learn and can apply it in your own role. Three things make that work.

First, it talks about your work. A new model launch means one thing to an engineer shipping an agent and something else to the person selling it, the investor pricing it, or the lawyer worried about who it could hurt. Cloo writes a note for each of those readers, in the voice of someone really good at that job, and gives them something concrete they can use that week.

Second, it's built to make you smarter over time. Under the daily brief is a library of the core ideas in AI (what weights are, how context windows work, why agents fail), written from the original research the way a great professor would teach it. Lessons get re-checked, and if one changes after you've read it, you see what changed.

Third, you can trust it. Every morning it leads with what the field is actually talking about, and every sentence goes back to a checked claim from an original source. Getting that right took weeks of reading real output and a lot of small decisions about what good looks like.

The way I put it to myself while building was that it has to run like a well-oiled machine for the news, the briefs and the lessons, so people can keep up without living on X and actually learn, remember and use it at work.

## What it looks like for each person

I designed Cloo one person at a time. Setup asks one question, "Which of these sounds like you?", and the rest follows from the answer.

| One question at setup | A lesson | Every part ends "In short" | An optional quick check |
| --- | --- | --- | --- |
| ![Role cards](screens/phone-setup.png) | ![Weights lesson](screens/phone-weights-top.png) | ![Recap](screens/phone-weights-recap.png) | ![Quick check](screens/phone-weights-check.png) |

If you build with AI (engineer, PM, founder), you see the building stories first. A model launch comes with what it changes about what you can ship, which claims are the company's and which anyone has tested, and a check to run before you switch. Terms like "context window" are explained in the sentence, with the full lesson a tap away.

If you work in deployment or go-to-market, like sales, solutions engineering or customer success, you get the same news from the customer's side. You see what it means for a conversation you're having this week, and a question worth asking in your next vendor review.

Investors and strategists get the stories that move markets, with an honest read on what the evidence shows and what it doesn't. People in policy, law and ethics get each story through the questions their work asks, like what rule applies, what has to be disclosed, and who could be harmed as it scales. Students get the ideas they'll be expected to know, in an order that builds, and the names of the people worth learning from. And if you skip the question, you get the Generalist view, which is the most important stories for the whole industry.

A few things are the same for everyone. The brief publishes itself at 6:00 every morning with up to five stories, and it never pads to hit a number. Lessons take under nine minutes and show the reading time up front. If you've been away, Cloo shows you the big stories you missed before today's. And nothing changes quietly. If a lesson you read gets updated, you'll see a note.

## How it works

![Cloo's architecture](screens/architecture.png)

There are five layers, and most of the system is plain code. I only used AI where the job needed judgment or writing.

1. Ingestion. Code checks a few hundred sources every 15 minutes and saves the title, link and date of anything new. It never stores whole articles.
2. Selection. Code groups every mention of the same piece of work, scores how much the field is talking about it, and compares that with outside lists of what's big. A story can't be picked without an original source, like the paper or the lab's own post.
3. The agent pipeline. Eight steps, each its own job that can safely retry. Smaller Claude models handle the narrow work, like deciding what's worth teaching and checking claims against quotes. The largest model only writes, edits and does the final read. Every call goes through one gateway that checks the output format and sets aside the worst-case cost before the call goes out.
4. Publishing. At 6:00 AM one database transaction publishes the edition. It refuses anything that cites an unchecked claim or has no original source, so a bug in the app can't get around the rule.
5. The reader app. Next.js on Vercel. Row-level security means each reader only ever sees published content and their own data.

Off to the side, a lesson keeper re-checks Foundations on a timer and re-reads sources for free before paying for any rewrite. At 5:00 AM a miss check looks for big stories Cloo doesn't have yet, and a health email at 6:40 tells me everything saved. There's more detail in [Architecture](01-architecture.md) and [Agents and models](02-agents-and-models.md).

## How it started

On November 12, while I was still deciding whether to keep going, I wrote this to myself:

> AI moves at the speed of Twitter, but Twitter is a bubble. If you're not inside it, you're not at the frontier, and you don't even know how fast things are moving. People repeat buzzwords like agents, reasoning and scaling without really understanding them. That's not because they aren't smart. Unless researching AI is your full-time job, you don't have the time to dig in, and you can't afford to pay someone to do it for you. I have a pile of saved articles I never get back to. If I'm lucky I read one, and five more show up. But my job, and every AI job interview, expects me to keep up and explain how this applies to our work and our world.

Later I found the surveys above and realized how many people felt the same way. What I kept noticing was the FOMO, and how many empty words get passed around. That isn't because people aren't smart. It's because they're busy, and keeping up with AI is close to a second job. So I wanted something a professional could read on the subway on the way to work, and a student could skim walking between classes, and come away actually understanding one more thing than they did yesterday.

I was the first user. Everything after that was about making it work for people in other seats, like engineers, salespeople, investors, policy people and students.

## At a glance

| | |
| --- | --- |
| My role | Founder and product manager. Every product, writing, ranking and agent design decision was mine. |
| How it was built | I directed two AI coding agents, OpenAI's Codex and Anthropic's Claude Code, with specs, reviews and a lot of "no, try again." |
| Timeline | First spec November 5, 2026. Live November 29, 2026. |
| Stack | Next.js, Supabase (Postgres), Inngest, Vercel, Claude models with OpenAI as a fallback. |
| Budget | About $100 a month for all AI calls. Free or entry tiers for everything else. Target of 30 to 40 cents per story. |
| Status | Free beta for invited readers. |

## The rest of the case study

1. [Architecture](01-architecture.md) covers the services, the daily schedule, and how it runs without me.
2. [Agents and models](02-agents-and-models.md) shows which steps are code, which are models, and which models.
3. [Working with a small budget](03-money.md) is about my money constraints and what they changed.
4. [Writing that sounds like a person](04-writing.md) is the hardest part, and the many rounds it took.
5. [The reader app](05-reader-app.md) walks through the screens and design choices.
6. [Decision log](06-decision-log.md) lists the big calls, what drove each one, and what I gave up.
7. [Building with AI coding agents](07-building-with-ai-agents.md) is how I ran two coding agents and kept the product decisions mine.

## What I'd do differently

I'd run one real story through the whole pipeline much earlier. For two weeks I tested pieces on their own, and the first real story on November 20 surfaced more problems in a day (stories held for no good reason, clunky writing, cost) than a week of tests had.

I'd keep pull requests small from the start. My first one ended up at 74 commits and about 22,000 lines. After that the rule was one goal per pull request, merged within a day or two.

And I'd write the voice down before writing any prompts. Writing was the trickiest part of the whole build. I wanted Cloo to write like the best professor you ever had, the one people fight to get into, but for people who aren't in the class, like a PM between meetings, a salesperson before a call, or a student between lectures. That professor starts with an example you already understand, says what a thing is before naming it, answers every "why," and never talks down to you. Models drift the other way, toward hedged, generic sentences full of jargon. It took eight rounds of reading real output and rewriting the rules ([Writing that sounds like a person](04-writing.md) walks through them), and it got better fastest once my style guide became the writer's instructions word for word. Before that, my notes lived in chat and kept getting lost between tools.

## What I'm watching next

To be honest about where it stands, the lessons already do the remembering and applying well, with recaps, diagrams, quick checks and a note for each role. The daily brief is newer, and the link from a news story down to the lesson underneath it isn't as visible on screen as I want yet. That's the next round of design work.

The number I care about most is the one I started with. 61% of workers in Henley's survey said they can't keep up. I want Cloo readers to say the opposite, so I'll be asking beta readers whether they feel more caught up than when they started. Beyond that, the beta is really testing whether people come back without me nudging them, whether they reopen a lesson when it's been updated, and whether the role notes feel like they were written for their job. After that come custom pathways, interview prep, and a paid plan I want to try at around $10 a month.

## Built with

Next.js on Vercel, Supabase, Inngest, Anthropic's Claude models (with OpenAI's as a fallback), Resend for email, Playwright for end-to-end tests, and Rough.js for the hand-sketched diagrams. The code was written by Codex and Claude Code and reviewed by me.

This repo is the write-up only. The app's code, prompts and editorial playbooks stay private.
