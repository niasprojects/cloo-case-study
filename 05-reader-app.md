# The reader app

*Part 5 of the Cloo case study.*

I wanted keeping up with AI to feel like learning something, the opposite of scrolling a feed. On November 5, while reviewing the first mockups, I wrote down the principle that shaped every screen after it. Nothing can be information overload, and it shouldn't feed FOMO. It needs to be helpful and make you better at your job, whether you're an AI strategist, a PM or an investor.

## Four tabs, one idea each

```mermaid
flowchart LR
    Setup["Setup<br/>'Which of these sounds like you?'"] --> Today
    Today["Today<br/>what the field is talking about,<br/>ordered for your role"] -->|"a term you don't know"| F
    F["Foundations<br/>the ideas everything<br/>else stands on"] --> P
    P["Pathways<br/>reading lists in the right order"] --> F
    Companies["Companies<br/>follow the labs you care about<br/>(coming soon)"]
```

Today is up to five stories, never forced to fill a number. Each story has a short, inviting title with the real news headline under it, a lesson-length explanation, an optional "More details" section, a quick check, and a note for your kind of work. Stories are ordered by how relevant they are to your role card. A "Big stories you should know" shelf keeps the landmark stories of the past month within reach, so a reader who was away for a week can catch up first.

![Today on desktop, November 30](screens/desktop-today.png)

These screenshots show the first brief Cloo published on its own, at 6:00 AM on November 30. The top box is the brief itself, with the subject word "today" underlined in Cloo's yellow pencil, a count of stories and minutes, and one line on how they were picked. Under it sits the quiet "Big stories you should know" shelf.

| Today on a phone | A story with "Catch up first" |
| --- | --- |
| ![Today on a phone](screens/phone-today.png) | ![Catch up first under a story title](screens/desktop-story-catch-up.png) |

When a story builds on earlier news, a short "Catch up first" line sits right under its title and links to those stories, so nobody has to read today's news without the context behind it.

Foundations is the library. The core path is 25 short lessons, 12 of them live at launch, plus tracks for going deep on one area.

Pathways are short reading lists on one subject, in the right order, so you never have to work out what to read next. Cloo keeps your place.

Companies is coming soon. The copy says it the way I wanted Cloo to sound: "Keep tabs on the best AI companies. Pick your favorite AI companies and let Cloo watch for new updates. Fresh drops straight to you, coming very soon :)"

![Foundations index on desktop](screens/desktop-foundations.png)

## One question at setup

![Setup asks which card sounds like you](screens/phone-setup.png)

Setup asks a single question: "Which of these sounds like you?" The cards went through several rounds. I started with job titles (AI PM, researcher, investor and so on) and ended up with five cards based on what people actually do with AI: AI builder ("You build things with AI. For engineers, product managers and founders."), Deployment and GTM ("You get AI into customers' hands and make it stick."), Investor and strategist, Policy, law and ethics, and Student, which is about programs and learning rather than job listings. Skipping the question gives you the Generalist view.

Researchers don't get a card. They're well connected and already know their field, and the point of Cloo is to share what they know with everyone else. I also kept researchers out of the AI builder description on purpose. As I put it at the time, I didn't want them to laugh at me.

I cut everything else from setup. There's no follow-up question, because the card's description does the job and every extra question is a reason to leave. There's no "how much do you know about AI?" question either. I took that out before launch, because one lesson pitched at a smart intermediate reader, with optional depth, is better than three versions of every lesson. And I stopped worrying about cards overlapping, since real jobs overlap.

## Inside a lesson

| The top of a lesson | Every part ends "In short" | Quick checks apply the idea | People to know |
| --- | --- | --- | --- |
| ![Lesson title](screens/phone-weights-top.png) | ![Recap](screens/phone-weights-recap.png) | ![Quick check](screens/phone-weights-check.png) | ![People to know](screens/phone-weights-rolecard.png) |

A lesson title is allowed to be a question if it hooks you ("What really changes inside an AI model when it learns?"). News headlines never are. The reading time sits at the top, and the main read stays under 8.5 minutes, with extra depth folded into short "Go deeper" sections. If the lesson has changed since you read it, a note at the top says what changed.

Each part ends with "In short," one line on the concept and a small numbered diagram. The diagram is drawn from the lesson's own data, so it costs nothing to make and updates when the lesson does. Then there's an optional quick check with a Skip button. It asks you to use the idea somewhere new. The weights lesson teaches with house prices, and its quick check is about food delivery times.

At the end, "For your work" has a note for your role card, a tool you can reuse ("Your toolkit"), and the next two lessons to read. "People to know" points to the people who shaped the idea, like Andrej Karpathy and his free course on building neural networks from scratch.

## The December redesign

A week after launch I redesigned the app. The first version worked, but it had too many places, boxes and colors, and it was starting to feel generated. My rule for the redesign was to keep it as simple as possible and high quality, and to stop adding new places.

| Home | Today | Foundations |
| --- | --- | --- |
| ![Home](screens/desktop-home.png) | ![Today](screens/desktop-today-dec.png) | ![Foundations](screens/desktop-foundations-dec.png) |

The color is a deeper ink I called Midnight. The fonts are Petrona for reading and Figtree for the interface. I picked them partly because they aren't the fonts every AI app uses. Every story and topic gets a small drawn cover, so you can tell a paper about models from a chip story before you read a word. The yellow flowers from launch became one small white star, and words you can tap get a thin hand drawn underline.

The rest was taking things away. Today is one calm list. A Save button replaced a separate glossary tab. Foundations has one switch between tracks by subject and pathways by goal, with a Start here track for anyone new.

## How it looked at launch

I wanted Cloo to look like a person made it. The design is editorial, with a serif for reading (Newsreader), a clean sans-serif for the interface (IBM Plex Sans), and a dark ink background by default, with a light theme.

Each color has one job, because inconsistency is the fastest way to make a product feel careless. Yellow is Cloo's pencil. It underlines the page's subject word once, marks things you can open when you hover, puts a thin line under real jargon (first use only, at most twice a paragraph), and points to where to start. Green is for you. It's the logo and your own progress, like finished checks, what you've read and what you follow.

I also wanted a few small moments that feel made by a person. The glasses in the logo glance around while a page loads. A pair of small, soft yellow flowers sometimes blooms in the margin where a reader lingers, and the same pair marks where to start in Foundations. Interface copy is meant to be smart and a little cheeky, inviting to people from all walks of life, and never annoying. Sign-in emails come in Cloo's colors and voice.

## Web first

The very first spec was iPhone-first, with a web reader on the side. On November 12, I switched to web first because it's faster to ship, works on every phone through the browser, and lets me test with real readers before paying for app store accounts. It works in in-app browsers too, because that's where people land when they tap a shared link. Native apps come later, on the same data.

---

*Next up is [the decision log](06-decision-log.md).*
