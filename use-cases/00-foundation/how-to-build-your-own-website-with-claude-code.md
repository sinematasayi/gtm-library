---
title: "8 prompts from empty folder to live website"
level: Set up
for: Non-technical people who want their own website, without a website builder
date: 2026-12-09
verified: 2026-12-09
---

# 8 prompts from empty folder to live website

**I give:** 8 prompts that take Claude Code from an empty folder to a live website.
**You get:** a fast, mobile-friendly site on your own domain that you own, understand and can change yourself.

Most AI-built websites look the same: default fonts, a purple gradient, filler text. These 8 prompts get you one that looks like yours, and that you can still change next year. I built [sinematasayi.com](https://sinematasayi.com) this way in three days, and it scores 99–100 on Google's Lighthouse check. The full code is open on [GitHub](https://github.com/sinematasayi/sinematasayi.github.io). You don't need to know how to code: Claude explains every term in plain words as you go.

## Why this works

Claude builds what you describe. Describe it vaguely and you get the average of every website it has seen. So these prompts make Claude plan before it builds, start from your brand, and check its own work before you see it.

The site is plain HTML and CSS. Imagine HTML as the skeleton of a web page: what's on it and in what order. CSS is the clothes: colours, fonts, layout. You won't write either yourself. No framework means nothing to update, nothing to break, and [free hosting on GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages).

## The 8 prompts

### 01 · Set the ground rules

Without rules, Claude moves fast and assumes you know what a terminal is. This prompt slows it down and keeps your private details out of a public repo.

```
I'm building my first website and I've never coded. Work with me like this, and save these rules as CLAUDE.md in this folder so they apply every session:
- Plain English, short sentences. Explain why before how.
- At the start of each session, ask me whether I want every command explained before you run it. One step at a time.
- When I need to click, sign in or approve something, stop and tell me exactly what to do.
- Build a static site: plain HTML and CSS. No framework, no build step.
- Never ask me for passwords, API keys or tokens. If I paste one, tell me to change it.
- Never invent text, numbers or reviews. Use my words, or a placeholder marked [YOUR TEXT].
- Ask for a clear yes before you create a GitHub repo, publish, or change DNS.
- The repo will be public. Before every commit, check for keys, phone numbers, private emails and postal addresses. Stop and ask if you find any.
My brand file [FILE NAME, e.g. "brand.md"] is in this folder and private. Add it to .gitignore so it never gets uploaded, explain what .gitignore does, and show me how to check it worked. If it was already committed or pushed, tell me and help me take it off GitHub.
```

### 02 · Plan from your brand

Most first sites fail before the first line of code: nobody decided who the site is for or what a visitor should do. Switch to plan mode first, so Claude asks and plans but changes nothing. No brand file yet? Make one with Brand Guide 101 [link, added once it's public].

```
Read my brand file [FILE NAME] for who I am, my voice, my colours and my fonts.
I want a personal website, [ONE PAGE OR SEVERAL PAGES]. It's for [WHO, e.g. "founders who need a GTM lead"], and the one thing they should do is [ACTION, e.g. "book a call"].
Anything my brand file doesn't answer, ask me one question at a time: pages and sections, content I have (logo, photos, texts), tone.
If what I describe needs logins, payments, a database or a shop, tell me plainly that a website builder fits better.
Then plan, before any code: the sections and what goes in each, the files and folders and why, and milestones I can check one at a time. Save it as brief.md and wait for my yes.
```

### 03 · Pick a reference and a direction

Without a reference, Claude falls back on the default look. Find screenshots of a site you love on [Dribbble](https://dribbble.com), [httpster](https://httpster.net), [Awwwards](https://www.awwwards.com), [Land-book](https://land-book.com) or [Godly](https://godly.website), or a ready-made design prompt on [meez.design](https://meez.design), [websiteprompts.ai](https://websiteprompts.ai) or [motionsites.co](https://motionsites.co).

```
My design reference: [SCREENSHOTS OR A DESIGN PROMPT, e.g. "two screenshots of a site I love"]. No reference? Offer me three style directions, one line each.
Borrow the style only, never text, logos or images, and keep it plain HTML and CSS.
Before any code, sum up the direction in one sentence (fonts, colours, layout, mood) and wait for my yes.
```

### 04 · Lay the foundations

Built without a plan, every colour change means hunting through files. Fonts loaded from Google send every visitor's IP address to Google, which privacy laws like the EU's GDPR frown on. And about 6 in 10 website visits come from a phone, so [MDN](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Media_queries) and [web.dev](https://web.dev/responsive-web-design-basics/) recommend starting with the small screen.

```
Lay the foundations from brief.md and the design direction we agreed.
1. Put colours, fonts, type sizes and spacing in one file as design tokens. Explain that changing a value there changes the whole site.
2. Host my fonts [FONT NAMES] in this repo instead of loading them from Google. Check the licences allow it, keep only the weights I use, and trim the files.
3. Build mobile-first: style for a phone screen first, then add styles for wider screens.
4. Build the page structure, with [YOUR TEXT] wherever my text is missing.
Then show me how to check that no request goes to Google.
```

### 05 · Build one section at a time

Ten changes in one message get half of them lost. One section, one check, one commit: if something breaks, you go back one step. Claude explains the options; the calls are yours. It's fine to rework the page halfway: I rebuilt mine into a new structure on day three.

```
Build and style one section per milestone, in the order of brief.md. After each one:
1. Start a local preview and tell me which address to open. Show me how to see it at phone size in Chrome, and how to try a style live with Inspect.
2. Wait for my changes. I'll give you one per message: a screenshot with the area circled, or a description. For design choices, give me 2–3 options with the trade-offs and your recommendation.
3. When I say it's done, commit it with a short message and move to the next section.
At the end, list the three design decisions I'm most likely to want to change.
```

### 06 · Add real content, then test phone and speed

Placeholder text is the clearest sign a site is unfinished, and large photos make it slow. Lighthouse is Google's free check: it rates a page on speed, accessibility and how easy it is for search engines to read.

```
Replace every placeholder with my real content. My texts are [WHERE, e.g. "in texts.md"] and my photos are in the images folder.
- Resize photos to the size they're shown at, compress any over 300KB, and load the ones further down the page only when a visitor scrolls to them.
- Give every image a width, a height and alt text.
- Read the page back and flag any filler or AI-sounding sentence.
Then check the page at phone size: nothing sticks out sideways, body text is at least 16px, buttons are easy to tap, the menu works. Fix what fails.
Finally, run Lighthouse in Chrome and explain the scores in plain words. Fix anything below 90.
```

### 07 · Add the finishing touches

These are the details visitors only notice when they're missing: a blank browser tab icon, an ugly link preview, a dead-end error page.

```
Add a favicon, a link preview image (1200x630), a title and description per page, a 404 page with a link home, and a sitemap. Tick each off as you go.
I'm based in [COUNTRY]. If I need a legal notice or privacy policy there, draft them (not legal advice). My postal address goes only there, after I approve it.
Then write me a README.md: what's where, and how to change and republish the site.
```

### 08 · Publish and connect your domain

GitHub Pages hosts plain HTML sites for free. Serving the site from a `docs/` folder keeps your notes, README and brand file off the live site. No domain yet? Delete the last paragraph: the free `github.io` address works. I bought mine on [Cloudflare](https://www.cloudflare.com/products/registrar/), which sells domains at cost, with no markup and no discount deals: a .com is about $10–11 a year, and some other endings cost less. Check the current price before you buy.

```
Publish my site on GitHub Pages.
1. Move the site files into a docs/ folder, so only the website goes online.
2. Ask for my yes, then create the GitHub repo [USERNAME].github.io, push the files and walk me through turning on Pages from the main branch and the /docs folder.
3. Remind me the files are public, and that anything ever committed stays in the history.
4. Give me the live link and check it: links, images, the phone layout, the finishing touches. Fix what fails.
My domain is [DOMAIN, e.g. "janedoe.com"], bought at [COMPANY, e.g. "Cloudflare"]. Give me the exact DNS records for that company as a table (type, host, value), using GitHub's custom domain guide. Tell me what to do about the proxy setting if it's Cloudflare. Check the records once I've added them, then turn on HTTPS. Tell me it can take up to 24 hours.
```

## How to use it

1. **Set up:** you need a Claude Pro or Max plan ([Claude Code comes with both](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan)), the Claude desktop app open on the Code tab, an empty folder, and a free [GitHub](https://github.com) account by prompt 08. Time: about a day if you move fast. I took three, because I read and approved every step. Then add Anthropic's [Frontend Design plugin](https://claude.com/marketplace/plugins/frontend-design), which makes Claude choose a design direction before it codes: type `/plugin install frontend-design@claude-plugins-official` and confirm. Screen looks different? Type `/plugin` and find it under Discover.
2. **Stay in default mode,** where Claude asks before every file change and command. It's slower, but you see everything it does and learn as you go. Use plan mode for prompt 02.
3. **Run the prompts in order,** one per message, and finish each before you paste the next. After prompt 08, open the live link on your own phone, scroll the whole page and tap every button. Send what breaks back to Claude with a screenshot.
4. **Make it stick:**
   - Always on: 01 → saved as CLAUDE.md, a note Claude reads at the start of every session in your site folder
   - Per task: 02–08 → paste when you reach that step

## If it goes wrong

**"I changed the site, but the live page still shows the old version"**
```
I changed [WHAT, e.g. "the headline"] and pushed, but the live site still shows the old version. Check that the push reached GitHub and that the Pages build finished. If both did, tell me how long to wait and how to hard-refresh my browser.
```

**"My push was rejected"**
```
My push was rejected. Explain in plain words what's on GitHub that I don't have on my laptop. Bring it in without losing my changes, then push again.
```

**Anything else**
```
This didn't work. I expected [WHAT YOU EXPECTED, e.g. "a table"]. I got [WHAT YOU GOT, e.g. "a long paragraph"]. Ask me one question at a time until you find the cause. Then give me the fixed prompt.
```

## Next

- Explore more use cases to set yourself up with AI: [GTM Library](https://github.com/sinematasayi/gtm-library)
- Built yours, or got stuck? Send me your link or your feedback: hello@sinematasayi.com
