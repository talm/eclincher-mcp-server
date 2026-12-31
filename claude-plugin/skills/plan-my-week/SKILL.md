---
name: plan-my-week
description: Plan, write and schedule a week of social media posts for the user's connected Eclincher profiles, shown as a calendar to approve before anything is scheduled. Use when the user asks to plan their week, fill their content calendar, or create a batch of posts.
---

# Plan my week

1. Call `list_brands` and `list_accounts`. Ask which brand if unclear. Skip expired profiles and tell the user to reconnect them. If many profiles are connected, ask which to plan for.
2. Call `get_scheduled_posts` for the next seven days with `postTypes` `scheduled`, `approved`, `pending` and `queued`, so the plan fills gaps and does not repeat posts. Posts awaiting approval can come back with no date: mention them separately and do not place them on the calendar.
3. If the topic or goal is unknown, ask one question: what should people know or do this week? Also confirm the time zone if unknown.
4. Write three to five posts, each adapted to its network rather than copied across. Use only facts the user gave or that you verified. Never invent offers, customers, quotes or statistics.
5. Show one calendar table: day, time with time zone, profile, full post text, media needed. Describe suggested times as suggestions unless they come from the user's own report data.
6. Ask for approval. Accept all, some, or edits. Schedule nothing before a clear yes.
7. For each approved post, call `create_post` with `scheduleTimes` in Unix milliseconds, using the UTC offset for that date. Networks that require media need it first; a YouTube video also needs `youtube.title`.
8. Check each `jobId` with `get_post_status`. Do not resend a pending post.
9. Finish with what was scheduled, what is pending and what failed.
