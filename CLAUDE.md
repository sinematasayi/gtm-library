# GTM Library

My public portfolio of GTM engineering use cases: case studies, skills, plugins, digital products and decks.

## Who I am
- GTM Lead in high-growth tech businesses, across marketing and sales, B2B and D2C.
- Mission: automate my own GTM job, then package it for brands that can't afford a GTM team.
- This repo is my public build log. Use cases grow as I go; each ships as a case study, a skill or plugin, a pitch and a post.
- Voice: plain English, first person, short sentences. Show the work and the results, no hype.

## Who this repo is for
Write every use case so these readers can take something away:
- **Technical builders:** skills, plugins and setups they can install, read and adapt.
- **GTM professionals:** working systems for pipeline, enablement and outbound, and how to build them with AI.
- **Marketing professionals:** how to get a brand found and recommended in AI answers (GEO), and how to measure it.
- **Brands:** proof of what these systems deliver, and a way to get them without hiring a full GTM team.

Life topics (finance, health, training) stay out of this repo.

## Safety rules — this repo is public
1. Never write API keys, tokens or passwords into any file except .env.
2. Before every commit, check the staged files for secrets, emails, phone numbers or client/prospect names outside /data. If you find any, stop and tell me.
3. If I paste a key into the chat, put it in .env and remind me why.
4. Case studies use "Target company" instead of the real name until I say it's pitched.

## How case studies are written
- A case study lives in its use-case folder's README.md, under "## Case study", when the use case is one build.
- When a use case has several reader-facing pieces (a case study and a guide, say), each gets its own file: `case-study-<topic>.md`, guides by their title. The README lists them in one "What's here" table: first column the theme, then Case study, Guide, with "–" where a piece doesn't exist yet.
- Only what readers use lives here. Posts and other platform copies are saved in my private claude-coach repo, under `content/`.
- Beginner guides (Set up, Work smarter) live in ai-with-sinem. Only GTM and GEO guides go here.
- Write them with the write-case-study skill (skills/write-case-study/SKILL.md). Structure, length, readers and checks live there.

## Naming rules
- Use-case folders: two-digit number + kebab-case, e.g. `use-cases/02-geo-audit-ai-visibility/`. Next use case takes the next free number.
- Skills and plugins: kebab-case, verb first, says what it does, e.g. `skills/score-icp-accounts/`.
- Planned skills: audit-ai-visibility, build-ai-search-battlecard, write-enablement-playbook, draft-outbound-messages, write-case-study.
- Files: lowercase-with-dashes. Every folder has a README.md.
- Commit messages: short, present tense, says what changed, e.g. `Add case study for ICP scoring`.

## Repo map
See README.md.
