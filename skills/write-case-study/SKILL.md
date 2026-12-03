---
name: write-case-study
description: Turn raw material in any form (voice-to-text dump, messy notes, build notes) into a case study about a GTM or AI build, structured as BLUF, context (problem, build, after), optional how to expand, and lesson. Platform-agnostic; a platform version comes after, with edit-draft-copy. Use whenever you ask for a case study or a write-up of a build or its results, even from a voice note.
---

# Write a case study

Turn build notes into a 3–4 minute case study a non-technical reader can follow and a builder can learn from. Platform-agnostic: this is the master copy that platform posts are made from.

## Roles

- **You give raw material in any form:** a voice-to-text note, messy notes, a build note. No structure needed.
- **Claude writes the whole case study:** structures the dump, expands it on its own initiative, picks the angle and reader, and drafts every section.
- **You supply only the facts you have** (numbers, the key enabler or blocker, what you'd do differently) and approve. Claude never invents them; gaps go in the one message in step 2.

## Steps

1. **Read the notes.** Read what the user gives you: build notes, the use case folder, the skill or plugin built, any numbers.
2. **Ask for what's missing, once.** List the gaps in one message: before/after numbers, the tools, the key enabler or blocker, what you'd do differently. Don't guess to fill them.
3. **Pick the main reader** (see Readers) and write for them.
4. **Draft** to the structure below.
5. **Check** against the list at the end. Fix what fails.
6. **Save.** If the project says where case studies go (for example a use case's README.md under `## Case study`), put it there. Otherwise ask. Show the draft before overwriting an existing case study.
7. **Offer a platform version:** "Want a LinkedIn, Instagram or Substack version? Run [edit-draft-copy](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills/edit-draft-copy) in adapt mode with this case study."

## Structure

### 1. BLUF (bottom line up front)
- A headline: one line that leads with the outcome and its KPI (e.g. "Cut lead research from 4 hours to 10 minutes per account"). No numbers yet: lead with the main change instead, and never invent a number.
- Then a few lines on the value: what we achieved, why the reader should care, and a pointer like "here's how you can do it for your business".
- One key enabler or one big blocker.

### 2. Context
Told as one flow: problem, then build, then after.
- **Problem:** the pain points, briefly, in words a non-technical reader gets.
- **Build:** what we built and why, with the tools, key steps and the skill or plugin link. Written for builders but in beginner-friendly language: explain each tool or term the first time it appears.
- **After:** the impact against the before state, with before/after numbers where possible (hours saved, pipeline, conversion rate, cost per lead, revenue). No proof yet? Write "Result: pending" and say what will be measured and when.

### 3. How to further expand (optional)
- How to replicate or scale it.
- Any maintenance needed to keep the results consistent.
- Leave this section out when there's nothing real to say.

### 4. Lesson (closing)
- What I learned.
- What I'd do differently.

## Readers

Name the one this case study helps most:
- **Non-technical learners:** want step-by-step, plain words, no assumed knowledge.
- **Technical builders:** want the skill or setup they can install and adapt.
- **GTM professionals:** want working systems for pipeline, enablement, outbound.
- **Marketing professionals:** want to get a brand found in AI answers (GEO) and measure it.
- **Brands:** want proof of results and a way to get them without a full GTM team.

## Voice

Plain English, first person, short sentences. Show the work and the results, no hype. Beginner-friendly even when the topic is technical.

## Checks

- Every number traces to the user's notes or a source they gave. Nothing invented.
- "Target company" instead of a real name until the user says it can be named. No emails, phone numbers or client names.
- Every tool or term is explained at first use.
- The after state answers the problem stated in Context.
- 3–4 minute read (roughly 600–900 words). Thin notes make a shorter case study; never pad.
- The Lesson includes what I'd do differently.
