# One-time cleanup: accounts we follow + YouTube retire list

Run this in a **Claude desktop app session on the computer where Chrome is logged into the Howspace accounts**, with the Claude in Chrome extension connected. Paste the prompt below as the first message.

---

## Prompt

You are cleaning up the accounts that Howspace's brand profiles **follow**. Use Claude in Chrome. Work in new tabs in my Chrome, where I'm already logged in.

**Accounts to clean (in this order):**
1. Instagram @howspacecom
2. Threads @howspacecom
3. Facebook Page "Howspace" (howspacecom). Act as the Page, not as my personal profile.
4. LinkedIn pages "Howspace" and "L&D Leaders". First check what a company page follows and whether it can unfollow. If a page can't follow anything, say so and skip it.
5. YouTube Howspace channel: its subscriptions (channels we subscribe to)

**Howspace context:** B2B SaaS for facilitated collaboration and learning. Buyers are L&D, HR, organisational development, change and transformation leaders in mid-market and enterprise organisations.

**KEEP an account if it is any of these:**
- a customer or partner (check the company in HubSpot when unsure)
- an L&D, HR, OD, change, facilitation or future-of-work person, brand, media outlet or event (e.g. Learning Technologies)
- a Howspace employee, L&D Leaders, or another Howspace account

**UNFOLLOW an account if it is any of these:**
- a consumer/B2C brand, celebrity, entertainment, meme, sport or politics account with no work/L&D angle
- an account with no posts in the last 12 months, or one that was deleted or changed into something unrelated
- spam, a bot, giveaways, crypto, or "follow for follow"
- an old campaign or event account that has ended
- a direct competitor
- **When in doubt, keep it** and list it as "unsure".

**How to work, for each platform:**
1. Open the account's Following list and read the whole list.
2. Before unfollowing anything, write every account into a Google Sheet called "Howspace social agent log", one tab per platform. Columns: `account, profile URL, decision (keep / unfollow / unsure), reason`. This makes every action reversible.
3. Unfollow the "unfollow" rows. Leave 20–60 seconds between unfollows, and do at most 50 per platform per day. If there are more, stop and tell me how many are left.
4. If a platform shows a warning, a captcha or "action blocked", stop on that platform immediately and tell me.
5. Avoid buttons that open browser confirm dialogs. If one appears and the browser stops responding, tell me.

**YouTube videos (do NOT change anything without my approval):**
1. In YouTube Studio → Content, list every video: title, publish date, visibility, lifetime views, and the last 90 days of views if shown.
2. Mark a video "retire" if any of these apply: it shows an old product UI or old branding/logo; it's an event recording or webinar more than 2 years old with low views; it's off-topic for L&D/HR/change buyers; it's outdated pricing, features or a recruitment video from past years; it's a duplicate.
3. Put the list in a tab "YouTube retire list" in the same Sheet, with a reason for each video. Then **stop and show me the list**.
4. Only after I approve, set the approved videos to **Unlisted** (not deleted, so existing links and embeds keep working).

**When finished:** give me a summary per platform (followed before, unfollowed, kept, unsure), the Sheet link, and the "unsure" accounts for me to decide.
