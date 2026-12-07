# Cloo

I'm Parnia, a product manager working on agentic chatbots at a bank. I built Cloo on the side, and this is the story of why, how, and the calls I made along the way.

Cloo is a small research companion that helps busy professionals keep up with the AI frontier and actually understand it. Each morning there's a short brief, and underneath it a library of lessons on the ideas behind the research. It went live at [readcloo.com](https://readcloo.com) on November 29, 2026.

I wrote the first spec on November 5, so it took about three and a half weeks to get live. It launched with 12 lessons and 72 notes written for specific jobs, inside a fixed monthly limit on AI spend. I made the product and writing calls, and two AI coding agents wrote the code. For the beta I'm going deep on product readers first, and the other jobs are marked coming soon.

Every night Cloo reads a few hundred sources. Most of them are research papers, posts from the AI labs about their own work, and a short list of outlets I trust. It notices what people in AI are talking about, because that's a good way to spot a story, but being popular never makes a claim true. Each story then has to answer five questions. How strong is the evidence? Does it change anything significant? Are people beyond the company discussing it? Is it useful to someone in your role? And why does it belong in the brief today? The few that hold up become a brief of up to three stories, and every claim in them is checked against the original before it goes out. I'm working on a public page that lists the sources Cloo reads, so anyone can see where the brief comes from.

Here's the real site on a phone as it looks in December, from the home page to Today, through a story and into Foundations.

<p align="center">
  <img src="screens/demo.gif" alt="A short walk through readcloo.com on a phone" width="300">
</p>

## Why I think it's worth opening every morning

Almost every job touches AI now, and almost everyone in those jobs is expected to keep up. The questions I've been asked myself, in interviews and at work, sound simple and are hard to answer well. "How do you keep up with AI research?" "What's the latest paper you've read that interested you?" "Which model would you use for what?" "How would you go about designing an agentic system?"

I'm not the only one hearing them. PM candidates at Sierra, an AI agent company, have [reported being asked](https://www.aced.io/questions/5868/how-you-keep-current-with-ai) "How do you keep up with the evolving landscape of artificial intelligence news?" And most people feel behind. In a [2026 Henley Business School survey](https://www.henley.ac.uk/news/2026/new-survey-finds-ai-acceptance-on-the-rise-but-workers-remain-overwhelmed-and-unsupported) of 2,900 UK workers, 61% said they can't keep up with the pace of change. In a [Resume Now survey](https://www.cpapracticeadvisor.com/2026/08/25/43-of-workers-say-their-ai-skills-are-behind-what-they-need-to-stay-competitive/189079/) of more than 1,000 US workers the same year, 43% said their AI skills are behind what they need to stay competitive.

There's no shortage of good material. YouTube has great explainers, there are newsletters and podcasts I'd recommend to anyone, and the labs write clearly about their own work. The trouble is that it all comes in pieces. One video explains how a model works, a newsletter covers this week's launch, a thread argues about what it means, and you're left to connect them yourself, between meetings. Most of it you watch once and forget by Friday. And very little of it tells you what to do with it in your own job.

Cloo is built for those people. They don't need more content. So the question I kept asking was why they would open Cloo instead of all of that. My answer is that Cloo puts it in order for you. It tells one connected story, from today's news down to the ideas underneath it, and it's designed so you remember what you learn and can apply it in your own role. Three things make that work.

First, it talks about your work. A new model launch means one thing to an engineer shipping an agent and something else to the person selling it, the investor pricing it, or the lawyer worried about who it could hurt. Cloo writes a note for each of those readers, in the voice of someone really good at that job, and gives them something concrete they can use that week.

Second, it's built to make you smarter over time. Under the daily brief is a library of the core ideas in AI (what weights are, how context windows work, why agents fail), written from the original research the way a great professor would teach it. Lessons get re-checked, and if one changes after you've read it, you see what changed.

Third, you can trust it. Every morning it leads with what the field is actually talking about, and every sentence goes back to a checked claim from an original source. Getting that right took weeks of reading real output and a lot of small decisions about what good looks like.

The way I put it to myself while building was that it has to run like a well-oiled machine for the news, the briefs and the lessons, so people can keep up without living on X and actually learn, remember and use it at work.

## What it looks like for each person

I designed Cloo one person at a time. Setup asks one question, "Which of these sounds like you?", and the rest follows from the answer.

| Today | A story | Foundations |
| --- | --- | --- |
| ![Today on a phone](screens/phone-today-dec.png) | ![A story's title card](screens/phone-story-cover.png) | ![Foundations on a phone](screens/phone-foundations-dec.png) |

If you build with AI, a model launch comes with what it changes about what you can ship and a check to run before you switch. If you work in sales or customer success, you get the same news from the customer's side. Investors get an honest read on what the evidence shows, and policy and legal readers get the rule that applies and who could be harmed. Skip the question and you get the general view.

For the beta I'm going deep on one of those first. Product readers get the most work, and the other jobs are marked coming soon. I'd rather have one note people would share with their team than six that are just fine.

Stories are short cards you tap through, and you can save any story or lesson for later.

## How it works

![Cloo's architecture](screens/architecture.png)

Most of the system is plain code, and I only used AI where the job needed judgment or writing. Code collects and ranks the news. A chain of Claude models, smallest first, decides what's worth teaching, checks each claim and writes the story. At 6:00 AM one database transaction publishes the brief, and it refuses anything that cites an unchecked claim. [Architecture](01-architecture.md) and [Agents and models](02-agents-and-models.md) go into the detail.

## How I know it's good

I can't read every story myself every morning, so the checking had to be built in.

Every claim in a story needs an exact quote from its source, and code makes sure that quote is really there, word for word. Then a model checks whether the quote actually backs up the claim. Once the story is written, every sentence has to trace back to a checked claim. The last read asks a different question, which is whether the story got the main point right. Every sentence can be true and the story can still miss what happened. Lessons also get read by a model playing a smart newcomer, and it marks every spot where it would get lost.

Some of it is just rules in code. Filler phrases get blocked before anyone sees them. The publishing step won't let a story out if it cites a claim nobody checked. And at 5:00 every morning, Cloo compares its picks with outside lists of what people are reading, so I find out if it missed something big.

I also asked Codex to look over the ranking and pipeline like a reviewer would, without changing anything, and then fixed what it found.

What I can't tell yet is whether it actually helps people. As of December 1, Cloo keeps a private log of when someone opens and finishes a story or lesson. That's how I'll see whether people come back.

## Deciding what deserves a busy reader's attention

This is the call I've changed my mind on the most.

On December 1 I added a gate that asked how much someone could actually use a story at work. It did what I wanted for general news. A widely covered story about the workers building AI data centers in Texas was fine journalism, but a busy PM couldn't do anything with it, and the gate kept it to one headline. Then I noticed the same gate could hold back research that matters a lot without being useful on Monday morning. A paper that changes what we think models can do might have no workplace use yet, and a reader still needs to know about it.

So I separated the questions instead of folding them into one score. How strong is the evidence, meaning what does the source actually establish? How significant is it, meaning how much could it change what we understand or what models can do? Are independent people discussing it? What might this particular reader do differently? And why read it now? Evidence decides what Cloo can say. Attention helps Cloo notice a story, but it never makes a weak claim more believable, and four outlets repeating one announcement count as one source. A paper that claims a big result also gets described as a claim until other experts have checked it.

The Texas story is the clearest case where popularity and significance pulled apart. It was one of the most covered stories that week and taught a reader very little. The opposite case is a dense paper only a few researchers are talking about that changes how something works. A good brief needs room for the second kind.

I'm still turning these principles into the selection rules, so I'm not calling it done. Here's how I'll judge whether the brief earns a reader's time. I'll look at how many readers finish a story once they start it, whether they come back the next morning, and what beta readers say when I ask whether they used something from Cloo at work that week. And once a week I'll check one published story against its sources myself.

I'd like readers to see the reasons too. The plan is a short public note on how Cloo picks stories, and a short reason on each one, like "Widely discussed" or "Important research."

## Since launch

## Since launch

The first two weeks were mostly fixing what I saw once it was live.

On December 1 only one story went out. Four others got stuck overnight because Cloo couldn't read their original source. Now a stuck story gets tried again every hour before 6:00, for free. I also found that one of the overnight alarms had quietly skipped a night, so those moved to the database's own timers.

I noticed the brief was drifting toward general AI news that a busy person couldn't do much with. So now Cloo asks how much someone could actually use a story at work. General news that doesn't pass shows up as one headline instead of a full story, and good research gets the first places. I also went through the sources by hand. I added feeds on security, software engineering, multi-agent systems and robotics, and turned off feeds that were mostly opinion.

In early December spending reached the AI account's limit after three busy days, and the limit held. I traced the cost to one step that was being sent whole papers, then built spend controls around it. Those are a daily allowance paced from the month, a hard limit per story, and saving every paid answer before it gets checked. Codex reviewed them before they shipped. [Working with a small budget](03-money.md) has the detail.

I'm also trying a different way to run the writing. Writing and reviewing a story was most of the API cost, so I set up a scheduled Claude session to draft stories overnight on a plan I already pay for, with the paid writer kept as a backup. I'm treating it as an experiment, not a finished answer. Code checks can confirm that a quote exists and that every sentence traces to a checked claim, but they can't prove the writing is as good, and a session that writes and reviews its own story is a different setup from two separate steps. So before I rely on it, I'm comparing both ways on the same saved inputs, looking at errors, how clear the explanation is, how many stories pass, whether they're ready before 6:00, and the total cost including my own time. I'm also testing how the backup behaves when the session is missed, runs halfway, or overlaps with the paid writer.

The brief is three stories at most, and I'd rather show fewer than pad it. On a quiet day Today fills with the best of the week, with agents first, then how models work, then frontier research. I also took a few weaker stories off the lists without deleting them, so old links still work.

Stories can also carry a picture or a worked equation now, but only when it actually explains the idea, and "For your work" notes only show when there's a real decision to make. [Writing that sounds like a person](04-writing.md) has examples.

I also kept running costs down outside the AI calls. Test builds now only run for the live site and for branches I mark as previews, and the code checks run once per change instead of twice. And I fixed a caching mistake that was making pages slow.

On December 6 I redesigned the whole app. It's darker and calmer, with new fonts and small drawn covers for every story and topic. [The reader app](05-reader-app.md) walks through it.

## How it started

On November 12, while I was still deciding whether to keep going, I wrote this to myself:

> AI moves at the speed of Twitter, but Twitter is a bubble. If you're not inside it, you're not at the frontier, and you don't even know how fast things are moving. People repeat buzzwords like agents, reasoning and scaling without really understanding them. That's not because they aren't smart. Unless researching AI is your full-time job, you don't have the time to dig in, and you can't afford to pay someone to do it for you. I have a pile of saved articles I never get back to. If I'm lucky I read one, and five more show up. But my job, and every AI job interview, expects me to keep up and explain how this applies to our work and our world.

Later I found the surveys above and realized how many people felt the same way. Keeping up with AI is close to a second job. I wanted something a professional could read on the subway on the way to work, and a student could skim walking between classes, and come away actually understanding one more thing than they did yesterday.

I was the first user. Everything after that was about making it work for people in other seats.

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

I'd run one real story through the whole pipeline much earlier. The first real story on November 20 surfaced more problems in a day than a week of tests had.

I'd keep pull requests small from the start. My first one ended up at 74 commits and about 22,000 lines. After that the rule was one goal per pull request, merged within a day or two.

And I'd write the voice down before writing any prompts. Writing was the trickiest part of the whole build. I wanted Cloo to write like the best professor you ever had, for people who aren't in the class. It took [eight rounds](04-writing.md), and it got better fastest once my style guide became the writer's instructions word for word.

## What I'm watching next

To be honest about where it stands, the lessons already do the remembering and applying well, with recaps, diagrams, quick checks and a note for each role. The daily brief is newer, and the link from a news story down to the lesson underneath it still isn't as visible as I want. Lessons are also moving to a new style with simple box diagrams and math worked one step at a time.

The number I care about most is the one I started with. I want Cloo readers to be the opposite of Henley's 61%, so I'll be asking beta readers whether they feel more caught up than when they started. Beyond that, the beta is really testing whether people come back without me nudging them, whether they reopen a lesson when it's been updated, and whether the role notes feel like they were written for their job. After that come custom pathways, interview prep, and a paid plan I want to try at around $10 a month.

## What building it taught me

The role notes taught me the most. The same model launch is a different story for the engineer building on it, the person selling it, the investor pricing it, and the lawyer worried about it. To write those notes well I had to understand what each of those people's weeks look like, and what they'd actually do differently on Monday.

Running agents every night on a small budget taught me the rest. Things break while I'm asleep. A source goes quiet, a story gets stuck, a schedule skips a night. I learned to plan for that up front with alarms, retries and spending caps, so the brief still goes out.

Writing specs for two coding agents changed how I write requirements too. When a spec was vague, I got back exactly what I wrote and not what I meant.

## Built with

Next.js on Vercel, Supabase, Inngest, Claude models with OpenAI as a fallback, Resend, Playwright and Rough.js.

This repo is the write-up only. The app's code, prompts and editorial playbooks stay private.
