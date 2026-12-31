---
name: weekly-social-report
description: Create a client-ready weekly social media report from Eclincher analytics, with results by profile, top posts and next steps. Use when the user asks for a weekly report, a performance summary, or a report to send to a client or manager.
---

# Weekly social report

1. Call `list_brands` and `list_accounts`. Ask which brand if unclear. If more than five profiles are connected, ask which to include. Skip expired profiles and list them as needing to be reconnected.
2. For each profile separately, call `get_builtin_report` with one ID in `profileIds` and `timeframe: "last7days"`: once with `reportType: "performance"` and once with `reportType: "post"`. Do not combine profiles in one call; a combined request can return no data even when a profile has some.
3. Poll each `jobId` with `get_analytics_job_status`, leaving a pause between polls. If every profile returns `noData` or zero posts, repeat the post report with `last30days` and label the page as a 30-day report.
4. Build one page, visual if this app supports it, otherwise Markdown:
   - **Headline**: the week in one sentence
   - **Key numbers**: with change from the previous period only if returned
   - **By profile**: one row each
   - **Top posts**: up to three, with the metric used to rank them
   - **What to do next week**: three actions tied to the results
   - **Footer**: brand, dates, "Source: Eclincher"
5. Use only returned values. Do not add reach across networks as if it were unique people. State plainly when a profile has no data. If followers, reach and views all come back as zero, write "not available" instead of reporting zeros as results.
6. Offer to plan next week's posts from the findings.
