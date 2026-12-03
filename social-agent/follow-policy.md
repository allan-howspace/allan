# Howspace social agent: follow / unfollow policy

The agent follows this file every time it runs. Change the rules here, not in the scheduled task prompt.

Status: **DRAFT, waiting for Allan to approve the ICP lists below.**

## Accounts in scope

| Platform | Account | How the agent acts |
|---|---|---|
| Instagram | @howspacecom | Logged-in browser (Claude in Chrome) |
| Threads | @howspacecom | Logged-in browser |
| Facebook | Howspace Page (howspacecom) | Logged-in browser, acting as the Page |
| YouTube | Howspace channel | Logged-in browser (subscriptions) |
| LinkedIn | Howspace page, L&D Leaders page | Logged-in browser; check first what a Page can follow |

## Who we follow (relevant)

Follow an account when it matches at least one of these and is active (posted in the last 90 days):

1. **Customers and named target accounts.** Companies in HubSpot that are customers, or are in an open deal or a target list.
2. **Our buyers and influencers.** L&D, HR, people & culture, organisational development, change and transformation leaders, and facilitators.
3. **L&D and future-of-work voices.** Analysts, authors and researchers (e.g. Egle Vinauskaite, Megan Torrance), plus L&D media and podcasts.
4. **Ecosystem.** Partners, consultancies that run workshops or change programmes, and events and awards we take part in (e.g. Learning Technologies).
5. **Our people and our own brands.** Howspace employees' professional accounts, L&D Leaders, Howspace regional accounts.

## Who we unfollow (not relevant)

Unfollow an account when any of these is true:

- Consumer or B2C brands, celebrities, entertainment, memes, sport, or politics with no L&D or work angle.
- No posts in the last 12 months, or the account was deleted or renamed into something unrelated.
- Spam, bots, giveaways, crypto, or "follow for follow" accounts.
- Old campaign or event accounts that have ended.
- Direct competitors (we track them through the battlecard work, not by following them from the brand).

**Never unfollow:** current customers, partners, employees, or anything on the keep list below.

## Daily limits

These keep the activity looking human and lower the risk of the platforms restricting the account.

| Platform | Max follows / day | Max unfollows / day |
|---|---|---|
| Instagram | 10 | 10 |
| Threads | 10 | 10 |
| Facebook Page | 5 | 5 |
| YouTube | 5 | 5 |
| LinkedIn | 5 | 5 |

- Leave a random pause of 30–120 seconds between actions, and work through one platform at a time.
- Follow only accounts that clearly match. If no account clearly qualifies, take no action that day.
- Never re-follow an account that was unfollowed in the last 90 days.
- If a platform shows a warning, a captcha or an "action blocked" message, **stop on that platform for 7 days** and report it in Slack.

## Where candidates come from

1. HubSpot: customer and target companies and their LinkedIn / Instagram handles.
2. People who engaged with our posts (likes, comments, shares) and match the relevant list.
3. Accounts tagged or mentioned in posts by accounts we already follow and rate as relevant.
4. Speakers and guests from our webinars and L&D Leaders sessions.

## Logging

Every action goes in the Google Sheet "Howspace social agent log" as one row:
`date, platform, account, action (follow/unfollow), reason (rule number), source`

The daily Slack summary lists what was followed and unfollowed and why, plus anything skipped.

## Keep list (never unfollow)

_To be filled in during the first cleanup pass, with Allan's approval._
