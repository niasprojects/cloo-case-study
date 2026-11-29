# Building with AI coding agents

*Part 7 of the Cloo case study.*

I'm a product manager, not a full-time engineer. I built Cloo by directing two AI coding agents, OpenAI's Codex and Anthropic's Claude Code. They wrote the code. I wrote the specs, made the decisions, read every output that a reader would see, and said no a lot. This page is about how that worked, and what I'd tell another PM trying it.

## How the work was split

```mermaid
flowchart LR
    Me["Me<br/>specs, decisions,<br/>review of real output"] --> Issues["GitHub issues<br/>one goal each,<br/>'Done when' lines"]
    Issues --> Codex["Codex<br/>reader app, accounts,<br/>Foundations drafts"]
    Issues --> CC["Claude Code<br/>pipeline, agents, QA,<br/>reviews and rewrites"]
    Codex --> PR["Small pull requests<br/>tests must pass"]
    CC --> PR
    PR -->|"changes a decision file?"| Me
    PR --> Main["main branch<br/>auto-deploys"]
```

Both agents read the same instruction file in the repository, so neither depended on the other's memory. I treated them like two engineers sharing a codebase. Before starting, an agent comments on the issue to claim it, never picks up one that's already claimed, and writes down any handoff at the top of a shared file. Pull requests stay small, one goal each, merged within a day or two, and unfinished work sits behind a switch instead of in a long-lived branch. Tests run before every pull request, with end-to-end browser tests for anything a reader sees. And they're never allowed to ask me to run database commands or click through a test of the plumbing. If something needs checking, they write a script or a test for it. The only things they bring to me are editorial and product decisions.

## Keeping the decisions mine

Coding agents are fast and confident, and without guardrails they quietly make product calls. So I listed the files that carry my decisions, which are the style guide, every agent's prompt and output format, which model runs each agent, the ranking code, the role playbooks, the reader-facing pages and the publishing rules. A check runs on every pull request and flags when any of them changed. The rule is that the agent proposes, shows the old and new wording side by side, and waits for me.

There's also one map of every agent with its job, its model, its inputs and outputs, and the checks that run after it. A test fails if that map stops matching the code, so I always know what each agent is given and what it's allowed to do.

## Codex and Claude Code reviewing each other

The writing work is where having two agents paid off. Codex drafted the first Foundations lessons from original sources. Claude Code reviewed them against my rules, rewrote one lesson as a gold example, and left Codex detailed notes on the issue. It said to cut the disclaimers that "show the machinery," name each source in full once and then call it "the study," and pointed out that the lesson on prompting was missing its own core finding. I read both versions and decided. That loop (one agent writes, another reviews against my written rules, I judge) produced better lessons than either agent alone, and it let me spend my time on the calls only I could make.

## What I learned

The biggest one was to run the real thing early. Two weeks of building in pieces looked like progress, and then the first real story through the whole pipeline found more problems in a day than a week of tests had.

When the agents felt slow, the problem was usually my setup. The model was fine. On November 19 I was frustrated because everything was slow and testing was painful. What fixed it was a fast local test loop, a test copy of the database that one script brings up to date, and a runner that pushes one story through the whole pipeline whenever I ask.

Feedback only sticks if it's written where the agent has to read it. What I said in chat got lost between sessions and tools. What I wrote into the style guide, which is literally the writer's prompt, stayed. The same goes for overcorrecting. Every rule I added fixed one problem and could cause another if it was applied without judgment, so I started building limits into the rules themselves, like "once," "one caveat" and "at most two."

I also got into the habit of asking an agent to argue a choice the way an expert would, whether that was a design critic, a senior engineer or an investor, and then making the call myself. They're good advisors and bad owners.

Last, budgets apply to the tools too. Free tiers, scheduler run limits and API caps all shaped what got built, and I had the agents design around them instead of upgrading.
