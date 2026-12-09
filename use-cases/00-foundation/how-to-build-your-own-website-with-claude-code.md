# How to build your own website with Claude Code

A step-by-step guide for beginners. You don't need to know how to code. By the end you'll have a one-page website in plain HTML and CSS, hosted free on GitHub Pages, on your own domain.

This is how I built [sinematasayi.com](https://sinematasayi.com). The full code is open on [GitHub](https://github.com/sinematasayi/sinematasayi.github.io).

**What you need:**
- A free [GitHub](https://github.com) account
- [Claude Code](https://claude.com/claude-code) and Git on your computer
- A brand file: a short document about who you are, your voice, colours and fonts. No brand file yet? Make one first with Brand Guide 101 [link, added once it's public]. It takes about 10 minutes.
- Optional: your own domain. I bought mine on [Cloudflare](https://www.cloudflare.com/products/registrar/). It sells domains at cost, with no markup on the first year or on renewals, so there are no discount deals either. A .com costs about $10–11 a year. Check the current price before you buy.

**Time:** about a day if you move fast. I took two to three days, because I read and approved every step.

**How to use this guide:** replace everything in `CAPITALS` with your own values. HTML is the content of a web page. CSS is the code that gives it its look: colours, fonts, layout. You won't write either yourself. Claude does, and explains it as it goes.

---

## Step 1. Create the repository

A repository ("repo") is a project folder that GitHub keeps a copy of. Your website will live in one.

1. On GitHub, click **New repository**.
2. Name it `USERNAME.github.io`, where `USERNAME` is your GitHub username. This exact name tells GitHub it's a website.
3. Set it to **Public** (free GitHub Pages needs a public repo) and tick **Add a README file**.
4. Download it to your computer. In a terminal:

```bash
git clone https://github.com/USERNAME/USERNAME.github.io.git
```

```bash
cd USERNAME.github.io
```

5. Copy your brand file into this folder. Public repo means anyone can read it. If your brand file is private, add its name to a file called `.gitignore` so it never gets uploaded.

## Step 2. Give Claude its rules

Start Claude Code in the folder:

```bash
claude
```

Ask Claude to create a file called `CLAUDE.md`. Claude reads it at the start of every session, so it's where your standing rules go. Mine has two parts:

```markdown
# USERNAME.github.io

My one-page personal website, hosted free on GitHub Pages.

## Safety rules — this repo is public
1. Never write API keys, tokens or passwords into any file.
2. No phone number anywhere.
3. My postal address only goes in the legal pages, and only after I approve it.
4. Before every commit, check the files against these rules. If anything breaks them, stop and tell me.

## How to work with me
- I'm a beginner. Explain every step like a beginner: the why before the how.
- Explain each command before you run it.
```

The second part matters most. It turns Claude from a builder into a teacher.

**Stay in default mode.** In default mode, Claude asks before every file change and every command. It's slower, but you see everything it does and learn as you go.

## Step 3. Plan before any code

Switch to **plan mode** (the mode picker in the Claude app, or Shift+Tab in the terminal). In plan mode, Claude thinks and asks questions but changes nothing.

Copy this prompt and fill in the capitals:

```text
I want to build a one-page personal website in plain HTML and CSS,
hosted free on GitHub Pages. No JavaScript, no frameworks,
no website builder, no dependencies.

Read my brand file BRAND-FILE-NAME for who I am, my voice,
my colours and my fonts.

The website is for: WHO SHOULD VISIT AND WHAT THEY SHOULD DO.
It should have these sections: SECTION 1, SECTION 2, SECTION 3.
Websites I like, if any: LINKS OR "none".

I'm a beginner. Before writing any code, make a plan:
1. The page sections and what goes in each
2. The files and folders you'll create, and why
3. The design decisions I need to make (colours, fonts, layout),
   with 2–3 options each and what you'd recommend
4. Milestones I can check one at a time

Ask me questions where you need my input.
```

Answer Claude's questions, change the plan until it feels right, then approve it.

## Step 4. Build the foundations

The first milestone is the skeleton, not the looks: the page structure, the fonts and your design tokens. Design tokens are your colours, font sizes and spacing, saved once with a name, like `--colour-accent`. Change a token and the whole site changes with it.

Two choices worth making here:
- **Host the fonts yourself.** If the page loads fonts from Google, every visitor's IP address goes to Google. In the EU that's a privacy issue. Ask Claude to download the fonts into your repo and trim them to the characters you need.
- **Keep it mobile-first.** Ask Claude to design for phones first, then widen for laptops. Most people will open your site on a phone.

## Step 5. Build one section at a time

Ask Claude to build and style one section per milestone: the top of the page first, then each section after it.

After each milestone, look at it on your own computer. In the terminal:

```bash
python3 -m http.server
```

Open `http://localhost:8000` in your browser. That's your site, running only on your laptop. Press Ctrl+C in the terminal to stop it.

Happy with it? Ask Claude to commit. A commit is a saved version with a short note, so you can always go back. Then move on to the next milestone.

To try a style live, right-click the page in Chrome, choose **Inspect** and change the CSS on the right. Nothing is saved, so play freely, then tell Claude what you want to keep.

## Step 6. Make the design calls

This is where it gets hard if you're not a designer. Colours, fonts, spacing, layout: every choice is a first, and at the start you can't tell what matters.

Ask Claude for options, not answers: "Give me three options for the headline font and explain the trade-offs." Claude explains, you decide. Your brand file keeps the choices consistent. It's fine to rework the page halfway. I rebuilt mine into a new structure on day three.

## Step 7. Add the finishing pieces

Ask Claude for these, one at a time:
- **Favicon:** the small icon in the browser tab.
- **Link preview image:** the picture that shows when someone shares your link (1200×630 pixels).
- **404 page:** what visitors see when a link is broken.
- **Meta descriptions:** a one-line summary per page, for search engines.
- **Legal pages:** in Germany and some other EU countries, a personal website needs a legal notice (Impressum) and a privacy policy. Claude can draft them. Check them yourself, and only put your address in after you've approved it.

## Step 8. Publish with GitHub Pages

1. Ask Claude to move the site files into a folder called `docs/`. This way, only the website goes online. Your README, CLAUDE.md and brand file stay in the repo but don't appear on the site.
2. Ask Claude to commit and push. Pushing uploads your commits to GitHub.
3. On GitHub, open your repo and go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, then the branch `main` and the folder `/docs`. Click **Save**.

After a few minutes, your site is live at `https://USERNAME.github.io`.

## Step 9. Connect your own domain

Skip this step if you're happy with the `github.io` address.

1. On GitHub, in **Settings → Pages → Custom domain**, type your domain (e.g. `YOURNAME.com`) and click **Save**. GitHub adds a file called `CNAME` to your repo. Before your next push, ask Claude to pull it in: "GitHub has a commit I don't have. Fetch and merge it."
2. In Cloudflare, open your domain and go to **DNS → Records**. Add the records GitHub's [custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) lists: four `A` records for your main domain, and one `CNAME` record for `www` pointing to `USERNAME.github.io`. Set each record's proxy status to **DNS only** (grey cloud), so GitHub can set up the secure connection.
3. Wait until GitHub shows the domain as working. That can take from minutes to a few hours.
4. Tick **Enforce HTTPS**. Your site now has the padlock in the browser.

Not sure what a record means? Paste the screen into Claude and ask.

## Step 10. Check it, then keep going

Run Google's **Lighthouse** check on your live site. It rates the page on speed, accessibility and how easy it is for search engines to read. In Chrome, right-click the page, choose **Inspect**, open the **Lighthouse** tab and click **Analyze page load**. Ask Claude to fix anything below 90. My site scores 99–100.

To make changes later, open Claude Code in the folder, describe the change, check it locally, commit and push. It's live within about 10 minutes.

---

## What I learned

- **You can use AI to learn how to use AI.** Tell it you're a beginner, and it explains every step as it goes.
- **The hard part is knowing what matters.** Claude explains the options, but the calls are yours.
- **Plan first, then build in small steps.** One milestone, one check, one commit. If something breaks, you only go back one step.
