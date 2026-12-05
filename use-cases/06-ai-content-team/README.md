# 06 · AI content team

**Goal:** Build my own AI content team via four skills that accelerate the from messy ideation to producing an publish-ready creative (e.g. captions, post, guide, case study) in my voice, with one brand file as the source of truth.

**Status:** built

## Case study

### I built my own AI content team to accelerate time from ideation to publish

I now take a raw idea from a voice note to publish-ready copy without a blank page and without a copywriter. Get started with these 4 Claude skills to do the work. Each has one job, and they all read the same brand file. Time saved per post: Result: pending (see After).

If you market a brand alone, or with a small team, you can build the same thing. The skills are public and free to install.

**Key enabler:** keeping the brand file separate from the skills. The skills hold the method; the brand file holds who I am and who I write for. That split is what made the skills shareable.

### Context

**Problem.** I had ideas everywhere: voice notes, half-written posts, things I built and never wrote up. Every piece started from scratch. Every platform needed its own version. And every time I asked an AI chat for help, I had to explain my brand, my audience and my tone again. The results sounded generic, and checking them took almost as long as writing.

**Build.** I built four skills. A skill is a short instruction file (`SKILL.md`) that teaches Claude one job; it loads only when that job comes up. I sorted them by job, not by step, so I can start wherever the idea is:

| Job | Skill | What it does |
|---|---|---|
| Intake | [sort-raw-ideas](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/sort-raw-ideas) | Turns a messy note into a clear assignment (topic, audience, platform, purpose) and a first draft in my words. "Not now" is a valid answer. |
| Writing | [edit-draft-copy](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/edit-draft-copy) | I write, Claude edits lightly, checks claims and offers alternatives. Its adapt mode turns an approved piece into a version for another platform. |
| Writing | [write-how-to-guide](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/write-how-to-guide) | Claude writes a whole step-by-step guide; I supply the facts only I have and approve. |
| Writing | [write-case-study](../../skills/write-case-study/) | Claude turns build notes into a case study like this one. It never invents numbers. |

Three choices made it work:
- **One brand file.** Voice, audience, topics and off-limits live in one file. Every skill reads it. When my brand changes, I change one file, not four skills.
- **Hub and spoke.** Each piece has one approved master copy. Every platform version is adapted from it, never from another platform's version, so facts can't drift.
- **Visible edits.** When Claude adds a line I didn't write, it marks it `[ADDED]`. When a gap needs my own words, it marks `[YOUR WORDS]`. Nothing ships until every marker is resolved.

The tools: Claude and Claude Code to build and run the skills, Git and GitHub to version them. My working setup and my brand file stay in a private repo. The public versions are anonymised releases anyone can install.

**After.** Result: pending. What I'll measure over the next month: time from idea to approved post, posts published per week, and how many lines I rewrite after Claude's edit. What has changed already: no piece starts from a blank page, no platform version is written from scratch, and I no longer re-explain my brand in every chat.

### How to further expand

- **Replicate it:** install the four skills, then write a short brand file: who you write for, your 2–4 topics, your tone in three words, where you post and what's off-limits. No brand file yet? Each skill asks these questions the first time.
- **Scale it:** add one platform file per channel (format, length, what works there). The skills read the file for the platform in play.
- **Maintain it:** review the brand file when your positioning changes. The skills themselves rarely need edits.

**What's next.** This is version one, and it grows as I do. Ideas on the list:
- **Editing beyond copy:** visuals and video, so a piece leaves the system ready to post.
- **Distribution:** scheduling posts based on my content strategy.
- **One plugin:** bundling the skills so they install in one step.

Got an idea for what this team needs next? Tell me: hello@sinematasayi.com.

### Lesson

**What I learned:** give each part of the system one job. One skill per job, one file for the brand, one master copy per piece. Every time two things shared a job, they drifted apart. I started with a separate skill just for adapting content to platforms. I dropped it once edit-draft-copy's adapt mode covered the same job with fewer moving parts.

**What I'd do differently:** Define the creative process clearly not only in "the steps" and what the skills need to do, but instead define their collaboration. For example, do they work in a sequence? If so, what is the desired results before passing onto the next stage stage of the creative process? Define a clear "handshake". Or, make the skills more modular, so that you can use them independently as every idea you have may have different maturities. 

## Skill / plugin
- [sort-raw-ideas](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/sort-raw-ideas)
- [edit-draft-copy](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/edit-draft-copy)
- [write-how-to-guide](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/write-how-to-guide)
- [write-case-study](../../skills/write-case-study/)

## One-page pitch

## Post
