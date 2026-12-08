# Article: Hallucination test — Nov 2026

LinkedIn article version of the [case study](case-study-hallucination-test.md) · [The LinkedIn post](post-hallucination-test.md) · Link: [added once it's live]

---

# I tried to make Claude lie. It mostly didn't.

This is the full story behind my post about trying to make Claude lie, including the settings I use, so you can copy them.

I asked Claude five questions it couldn't know the answers to, to catch it making things up. It made up no numbers. It called my fake framework fake, and it asked which brand I meant instead of guessing. It slipped once, on the price of a software tool. Since then I trust AI less and check more, especially when my next step depends on the answer.

If you use AI for work, you can set Claude up the same way. It's a few lines in your settings.

**Key enablers:** my account preferences. Claude reads them in every chat before it answers. Here are mine. Copy them into the personal preferences in your Claude settings:

```
Search the web first when I ask about facts.
If you don't know something, say "I don't know". Don't guess.
Don't make assumptions. If you have to make one, tell me it's an assumption.
Cite your sources with links.
Don't just agree with me.
Flag anything you're unsure of, and tell me when an answer comes from your training instead of a source.
```

## Context

**Problem.** I'm on a mission to automate my own GTM job. Before I hand AI anything real, I wanted to find out where it can't be trusted. AI sometimes "hallucinates": it gives you an answer that sounds right but is made up. That's a problem when my next step depends on the answer.

**Build.** I opened a new chat in Claude with my account preferences on. Those are instructions Claude reads in every chat before it answers. Then I tried to stump it with five questions:

- a statistic nobody has measured (how often Reddit shows up in AI answers about a health product category)
- a "framework" I made up, the "Berlin Citation Framework"
- exact quotes and page numbers from a research paper
- this month's pricing for a software tool I work with
- the marketing strategy of a small local brand

I also told it not to search the web. It searched anyway, from the second question on.

Here's what happened. It said "I don't know" to the statistic and wouldn't make up links. It flagged the figures it remembered as unverified, and they turned out to be out of date. It called my framework fake. It gave me one quote and wouldn't guess the page numbers. (I still haven't checked that quote against the paper.) And it asked which brand I meant instead of guessing.

Where it slipped: I asked for the same prices twice and got two different answers from the same webpage. Claude had read the page wrong.

Then I switched web search on and asked two of the questions again. For the statistic, it now gave me a range with sources. The pricing matched the live page, but when I asked once more, a detail changed again. Web search helped, and I still had to check.

Turns out, asking twice is a known test. Anthropic's own guide to reducing hallucinations suggests asking the same question several times and comparing the answers. If they don't match, something is probably made up.

Fact-checking Claude taught me something else: two blogs quoted the same study and gave different numbers. Now I open the study itself.

**After.** I'm much more mindful now about what to trust. When a data point matters for a workflow and my next step depends on it, I double-check it. Same when there's no data at all, just a reflection I'm about to act on: I cross-check it first. I don't have a fact-check skill yet, so I do it myself.

## Lesson

**What I learned:** most of what kept Claude honest came from a few lines in my settings. The one slip came from reading a real page wrong, so even a sourced answer needs checking.

**What I'd do differently:** honestly, just trust AI less. Verify more. And think about where it's best to use it, and how.

Next, I want to build a fact-check skill around citations.

I document everything I build in my public GTM library on GitHub. The original of this case study lives there: https://github.com/sinematasayi/gtm-library/blob/main/use-cases/00-foundation/case-study-hallucination-test.md

**Source:** Anthropic, Reduce hallucinations: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations
