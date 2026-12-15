---
type: case study
status: approved
piece: ai-content-team
last_updated: 2026-12-10
---

# I built my own AI content team. It took several rounds to get right.

My AI content team is a set of Claude skills. Together they take a raw idea to a publish-ready piece in my voice. I didn't get there in one go. My first set worked for my first pieces. Then I needed more, kept adding skills, and at one point had so many that I lost the overview. It took several rounds to reach a team I actually use: every skill has one task, the skills share one set of rules, and each step hands over something specific to the next.

If you're about to build your own, this is what I'd plan before writing a single skill.

**Key enabler:** defining the handshakes. What does good look like at the end of one step? When do you pass it on, and what exactly do you pass on?

## Context

**Problem.** Before any skills, one idea could take me 3 to 5 hours: structuring my unstructured thoughts, matching them to my content pillars, drafting the copy and planning when to post it. I started with an idea, before planning it strategically. My first set was four skills, grouped by creative stage: one for sorting raw ideas, one for editing my drafts, one for guides and one for case studies. Then I realized I had more needs than they covered. Each new need became another skill, and some of them did half of another skill's job. The back-and-forth cost me a lot of time, and I lost the overview.

**Build.** A skill is a short instruction file (`SKILL.md`) that teaches Claude one job. It loads only when that job comes up. When I realized the skills couldn't do the job I needed, I stepped back and designed the whole process from scratch. I spent over two days planning it in claude.ai before changing any skill. The skills now sit in three steps.

First, I decide what an idea should become. idea-check reads my raw note and answers in one line: why I'm making it, where it goes, what kind of piece it is, whether I write it or Claude does, and which skill comes next. It never writes the piece itself. If I need to know more first, research finds 5 to 8 sources and gives me a short brief, still without writing any copy.

Then I create. There's one skill per kind of piece: create-guide for guides, create-case-study for case studies like this one, and create-copy for everything else, from posts to emails. When I've written something myself, edit tidies it up and leaves it mine.

Last, I finish. Once a piece is done, create-copy turns it into a version for another platform. It always starts from the finished piece, so the versions never drift apart.

The one line from idea-check is the clearest handshake in the system. The next skill knows what it's making, for whom and where, before it writes a word.

Everything that isn't an instruction or a step moved out of the skills into shared files. My brand file holds my voice and who I write for, so the skills only hold the method. That split is what makes them shareable: someone else can swap in their own brand file. A checklist (`checks.md`) is what every skill runs before it hands anything over: nothing invented, no private details, my voice. And a template per type of piece (guide, case study, post, essay, script) says what good looks like. When a rule changes, I change it in one place.

Along the way I retired five skills. I also dropped a skill for adapting pieces to other platforms before I'd built it, because create-copy could already do that from the master copy. This is what I call leaning out my process.

Then I started testing. Every skill gets one real piece, start to finish, and one row in a test log: what went wrong, and which file gets the fix. The first test was a case study. The first draft sounded curated, because the skill took its tone from a polished example and smoothed out my answers. The fix went into the brand file (my own writing as voice samples), the checklist and the case study template. The second test was a LinkedIn post. It put a copy-paste prompt into the post, which made it too long, so the LinkedIn file now says what goes into a post, what a good structure looks like and what stays in the case study.

**After.** The team serves my purposes better now. It has fewer skills where I could consolidate, and very specific ones where I need them, so I can work more directly with AI. In the first two tests nothing was made up, and I rewrote some lines by hand to make the first examples fully mine. Result: pending on time per piece, which I'll measure once every skill has passed its test.

## Build your own

**Copy it.** Start in plan mode, before any skill exists:

```
Stay in plan mode. Before we build anything, help me map my content process:
1. The steps, in order, and what each one is for.
2. For each step: what goes in, what comes out, and what good looks like before it moves on.
3. One skill per job. If two skills would share a job, merge them.
4. The folder structure: skills, shared rules, templates. Show it to me before you create any file.
Ask me one question at a time.
```

**Maintain it.** Keep a test log. One row per real piece: what went wrong, and which file gets the fix. Then fix it in that one file, never in every skill.

## Lesson

**What I learned:** be clear on what you're building, why you're building it and how you'll use it day to day. Less is more. Don't over-engineer it with skills you won't use. Too many skills confuse the AI, which may pick the wrong one, and they confuse you too. In the end, you'll only use what's easy to use. Setting everything up can be cumbersome, especially around a complex process. And I don't think we talk enough about hygiene: going back to our skills and Claude files as often as we should, so they evolve as our needs and projects evolve. So whatever I put out has to be as standardized as possible, and as detailed as possible. Finding that trade-off isn't easy, and I'm still learning as I go.

**What I'd do differently:** align on the folder structure in plan mode before executing anything. Lay out the process first and define the handshakes from one step to the next. Be very specific about what good looks like, when you pass it on and what you pass on.

Next, I'm testing every skill on a real piece, starting with this case study.
