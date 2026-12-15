---
type: case study
status: approved
piece: ai-content-team
for: people in marketing or GTM, not technical, who want to build their own AI content team
purpose: show how the build really went, so you plan the process and the handoffs before you write a skill
last_updated: 2026-12-15
---

# I built my own AI content team. It took several rounds to get right.

My AI content team is a set of Claude skills. Together they take a raw idea to a publish-ready piece in my voice. I didn't get there in one go. My first set worked for my first pieces. Then I needed more, kept adding skills, and at one point had so many that I lost the overview. Now every skill has one task and one role, just like an employee would. Each skill hands over something specific to the next step, and a second Claude (aka the magic "subagent") checks the work before I see and review it.

If you're about to build your own, this is what I'd plan before writing a single skill. Take this from a friend.

**Key enabler:** Clearly define your handshakes along the process. What does good look like at the end of one step? When do you pass it on, and what exactly do you pass on?

## Context

**Problem.** Before I used any skills, one idea could take me 3 to 5 hours: structuring my unstructured thoughts, matching them to my content pillars, drafting the copy and planning when to post it. My first set was two simple skills: one for sorting raw ideas, one for editing my drafts. Then I realized I had more needs than they covered. Each new need became another skill, and some of them did half of another skill's job.

What annoyed me most was the going back and forth. Whenever I changed something that other files depended on, I needed a good overview to make sure the change was reflected in everything else that referenced it.

**Build.** A skill is a short instruction file (`SKILL.md`) that teaches Claude one job. It loads only when that job comes up. When I realized the skills couldn't do the job I needed, I stepped back and spent over two days planning the whole process before changing any of them.

I decided on task-based skills. They are indeed like employees: each one is named after its task. For example, create-guide is my guide writer, create-case-study writes case studies like this one, and create-copy is the copywriter for everything else. When I've written something myself, copy-editing is my personal editor. It gets the piece ready to publish and leaves it mine.

Before anyone writes, there's the idea. I send a voice note, and save-idea turns it into a short note on a Notion board, which also holds my posting schedule. The note says where the idea fits and keeps my raw words underneath, so the next skill knows what I meant before it writes a word. That's the first handshake. Whenever I need facts first, research finds sources and gives me a brief. Once a piece is done, create-copy turns it into versions for other platforms, always from the finished piece, so they never drift apart.

And then... it had to change again. Changes really only occur as you evolve, because your ideas and the process evolve. You want to improve the process and make things faster, and the more you apply it, the more you learn how to optimize and lean your processes. That's why the planning is so important. But I got to understand that no matter how much you plan, there will always be a part you didn't anticipate once you start using your skills heavily. That's why you need a setup that is modular, so you can change things. And that's why I chose to do the skills by task, and not by platform.

I wanted to automate as much as possible, so I standardized the skills. A skill holds its method and nothing else. The references sit outside: my voice is in a brand file, the rules are in a checklist, and a template says what good looks like for each content type. When a rule changes, I change it in one place.

Then there's quality control. Whoever wrote a piece is a poor judge of it, and that includes Claude. So a second Claude that didn't write the piece checks it against my brand and the facts. In Claude Code this is called a [subagent](https://code.claude.com/docs/en/sub-agents): a separate Claude with its own instructions. Mine can't change the piece. It only reports what's wrong. So there's a clear separation of roles.

I'm testing all the skills I build. Admittedly, not all of them have had their turn yet. Each one gets a real piece and a row in a test log: what went wrong, and which file gets the fix.

**After.** The team serves my purposes better now. It has fewer skills where I could consolidate, and very specific ones where I need them, so I can work more directly with AI.

**Result:** First case studies and guide written and published within a matter of days.

## Build your own

This is the prompt I'd start with. Claude interviews you about how you work today, and only then suggests skills. Use it in Claude Code, a version of Claude that works with the files on your computer. Switch on [plan mode](https://code.claude.com/docs/en/permission-modes), where Claude writes a plan and waits for your OK before it edits your files:

```
I want to plan my own AI content team: a set of Claude skills that each do one job.
Stay in plan mode and don't create any files yet.

First, interview me about how I make content today. Ask me one question at a time. Find out:
- what I make, and for which platforms
- every step, from the first idea to the finished piece
- where I lose the most time
- which steps I want to keep doing myself

Then show me my process as a list of steps.
For each step: what goes in, what comes out, and what good looks like before it moves on.
Wait for my OK.

Only then suggest the skills. One skill per job, and as few as possible.
If two skills would share a job, merge them.
Show me the folder structure too, and wait for my OK before you create anything.
```

If you'd rather use skills than build them, I've shared [some of mine](https://github.com/sinematasayi/ai-with-sinem/tree/main/skills). It's an earlier set than the team you just read about. Each skill comes with its own install steps.

## Lesson

**What I learned:** be clear on what you're building, why you're building it and how you'll use it day to day. Less is more. Don't over-engineer it with skills you won't use. Too many skills confuse the AI, which may pick the wrong one, and they confuse you too. In the end, you'll only use what's easy to use. Setting everything up can be cumbersome, especially around a complex process. And I don't think we talk enough about hygiene: going back to our skills and Claude files as often as we should, so they evolve as our needs and projects evolve. So whatever I put out has to be as standardized as possible, and as detailed as possible. Finding that trade-off isn't easy, and I'm still learning as I go.

**What I'd do differently:** align on the folder structure in plan mode before executing anything. Lay out the process first and define the handshakes from one step to the next. Be very specific about what good looks like, when you pass it on and what you pass on.
