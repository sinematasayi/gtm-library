# 06 · AI content team

**Goal:** Build my own AI content team via a set of skills that accelerate the path from messy ideas to a publish-ready creative (e.g. a caption, post, guide or case study) in my voice, with one brand file as the source of truth.

**Status:** built

## Case study

### I built my own AI content team to accelerate time from ideation to publish

I now take a raw idea from a voice note to publish-ready copy without a blank page and without a copywriter. A set of Claude skills covers the ideation and content production. Each has one job, and they all read the same brand file. What used to take me 3 to 5 hours per idea now takes minutes (see After).

If you market a brand alone, or with a small team, you can build the same thing. The skills are public and free to install.

**Key enabler:** keeping the brand file separate from the skills. The skills hold the method; the brand file holds who I am and who I write for. That split is what made the skills shareable.

### Context

**Problem.** I had ideas everywhere: voice notes, half-written posts, things I built and never wrote up. Every piece started from scratch. Every platform needed its own version. And every time I asked an AI chat for help, I had to explain my brand, my audience and my tone again. The results sounded generic, and checking them took almost as long as writing.

**Build.** Everything about my brand lives in one brand file: my voice, who I write for, my content pillars and what's off-limits. Every skill reads it before it does anything. If you don't have a brand file yet, the skill asks you a few questions first.

I started out with four skills. A skill is a short instruction file (`SKILL.md`) that teaches Claude one job; it loads only when that job comes up. I grouped them by creative stage, but each one works on its own, so I can start wherever the idea is:

| Stage | Skill | What it does |
|---|---|---|
| Ideation | [sort-raw-ideas](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/sort-raw-ideas) | Takes a messy note or voice memo and finds where it fits in my brand: which content pillar (the core themes my brand stands for), who it's for and which platform suits it. Then it writes a first draft in my words. |
| Creation | [edit-draft-copy](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/edit-draft-copy) | I write the draft. Claude polishes it lightly, checks the facts and suggests options. It also turns a finished piece into a version for another platform, for example a case study into a LinkedIn post. |
| Creation | [write-how-to-guide](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/write-how-to-guide) | Claude writes a full step-by-step guide to a format I defined: structure, length and voice. I add the facts only I have, and approve. |
| Creation | [write-case-study](../../skills/write-case-study/) | Claude turns my build notes into a case study in a fixed structure I set, like this one. It asks for missing facts and never invents numbers. |

Light correction is the default. For most pieces I write the words and Claude only corrects them. I review everything, so every piece stays mine. For guides and case studies I defined what good looks like, and Claude writes to that format.

The tools: Claude and Claude Code to build the skills, Git and GitHub to version them. Day to day, my skills run in Claude for strategy and direction, while ChatGPT does the heavy lifting on text and images. My working setup and my brand file stay in a private repo. The public versions are anonymised releases anyone can install.

**After.** Before, one idea could take 3 to 5 hours: structuring my unstructured thoughts, aligning them with my content pillars, drafting the copy and building a posting schedule. It cost time, and my creativity suffered too. Now it takes minutes, and I can work through up to 9 ideas a day. The scheduling can even be automated. What I'll keep tracking: posts published per week, and how many lines I rewrite after Claude's edit. What has changed already: no piece starts from a blank page, no platform version is written from scratch, and I no longer re-explain my brand in every chat.

### How to further expand

- **Replicate it:** install the skills, then write a short brand file: who you write for, your 2–4 topics, your tone in three words, where you post and what's off-limits.
- **Scale it:** add one platform file per channel (format, length, what works there). The skills read the file for the platform in play.
- **Maintain it:** review the brand file when your positioning changes. The skills themselves rarely need edits.

**What's next.** This is version one, and it grows as I do. Ideas on the list:
- **Editing beyond copy:** visuals and video, so a piece leaves the system ready to post.
- **Distribution:** scheduling posts based on my content strategy.
- **One plugin:** bundling the skills so they install in one step.

Got an idea for what this team needs next? Tell me: hello@sinematasayi.com.

### Lesson

**What I learned:** give each part of the system one job. One skill per job, one file for the brand, one master copy per piece. Every time two things shared a job, they drifted apart. I started with a separate skill just for adapting content to platforms. I dropped it once edit-draft-copy could turn a finished piece into a platform version itself, with fewer moving parts.

**What I'd do differently:** Define the creative process clearly not only in "the steps" and what the skills need to do, but also in how they work together. For example, do they work in a sequence? If so, what is the desired result before passing on to the next stage of the creative process? Define a clear "handshake". Or, make the skills more modular, so that you can use them independently as every idea you have may have different maturities. 

## Skill / plugin
- [sort-raw-ideas](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/sort-raw-ideas)
- [edit-draft-copy](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/edit-draft-copy)
- [write-how-to-guide](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/write-how-to-guide)
- [write-case-study](../../skills/write-case-study/)

## One-page pitch

## Post
