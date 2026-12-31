---
name: ai-visibility-scorecard
description: Build a one-page AI Visibility scorecard showing how often AI engines such as ChatGPT, Gemini and Perplexity mention a brand, how it ranks against competitors, and which prompts it wins or loses. Use when the user asks how visible their brand is in AI answers, whether ChatGPT recommends them, how they rank against competitors in AI search, or for an AEO or GEO report.
---

# AI Visibility scorecard

Produce one page the user can present or forward without editing.

## Get the data

1. Call `list_brands`, then `list_ai_visibility_companies` for the brand. If the brand is unclear, ask. Do not scan every brand; these calls are limited.
2. If the result is `SETUP_REQUIRED`, give the returned `setupUrl`, say a scorecard is possible once the company is set up and has results, and stop.
3. Call `get_ai_visibility_dashboard` twice for the company, with `reportType` `platform` and `visibility`, both with `timeframe: "last30days"` unless the user names a period.
4. Poll each `jobId` with `get_ai_visibility_job_status`, leaving a pause between polls.

Do not run a new check or website audit.

## Build the page

Make a visual page if this app supports one, otherwise a clean Markdown page. In this order:

1. **Headline**: one sentence with the most important true finding, such as rank among tracked competitors.
2. **Score row**: visibility score, share of voice, average position, and each change if returned.
3. **Leaderboard**: the brand and its tracked competitors by visibility score, with the brand highlighted.
4. **By engine**: visibility score per AI engine, strongest to weakest.
5. **Where you win and lose**: up to three top prompts and three weakest prompts.
6. **Do next**: three specific actions, each tied to a weak prompt, weak engine or citation gap on the page.
7. **Footer**: company, period, and "Source: Eclincher AI Visibility".

## Rules

- Use only returned values. Leave out any section with no data and say so below the page.
- An engine shown as "—" for every company was not measured. Leave it out and say so, even if another table shows it as 0%.
- Keep visibility score, share of voice, rank and mentions distinct.
- If the brand ranks low, say so plainly.
- Mark the actions as suggestions, not measured results.
- Offer one next step: draft posts or content for the weakest prompt.
