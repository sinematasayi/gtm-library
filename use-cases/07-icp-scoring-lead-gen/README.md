# ICP scoring & lead gen

Score accounts and leads against your ICP, qualify them, and build pipeline from LinkedIn post engagers

Status: not started

## What it is
Outbound only works on the right people. This use case finds leads, scores each one from 0 to 10 against the ICP section of the [GTM Hub](../01-gtm-hub/) file, explains the score, and marks it qualified or not. Qualified leads go to the [outbound agent](../05-outbound-agent/).

## What's planned
- **score-icp-accounts** (skill): a 0–10 score with a reason and a qualified yes/no for each account or lead.
- **Lead gen from LinkedIn**: pull the public engagers of a post with Apify and score them with the skill.

Together with the outbound agent, this makes up the Pipeline kit plugin.
