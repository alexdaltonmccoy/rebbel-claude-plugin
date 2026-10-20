---
name: weekly-posts
description: Plan and schedule a small business's social posts for the week with Rebbel. Use when the owner asks for this week's posts, a week of content, what to post, or wants drafts to look over and schedule. Sets the brand up from the owner's website first if there is no brand yet.
---

# Weekly posts with Rebbel

Get the owner a week of posts in their brand's voice, let them pick and change them, and schedule only what they say yes to. This skill uses the Rebbel connector.

## Rules that never bend

- Nothing is scheduled or posted until the owner says so in this conversation. Before you approve, schedule or publish a post, name the post, the channel and the day and time, and wait for a clear yes. "These look good" about the drafts is not a go-ahead to schedule.
- Never invent facts about the business: prices, hours, offers, locations, names, results, reviews. Use only what Rebbel returns for the brand and what the owner tells you. If a post needs a fact you do not have, ask for it.
- If a post needs a photo, ask the owner for one. Do not describe or substitute one yourself.
- Do not rewrite post copy yourself. Pass the owner's words to Rebbel's change tool and show what comes back.
- Speak in plain words. Never show the owner a tool name. Say "schedule" or "looks good", not "approve".

## Steps

1. **Find the brand.** Call `list_brands`. If there are several, ask which one. If there are none, ask for the owner's website and call `create_brand` with it, then tell the owner in a sentence or two what Rebbel found on the site. If the scan came back thin, ask for the basics it is missing (what they sell, who buys it, where) before drafting.
2. **Check where posts can go.** Call `list_connections`. Scheduling needs a connected account. If none is connected, give the owner the connect link the tool returns, exactly as written, and do not schedule until they tell you it is done. Drafting can go ahead meanwhile.
3. **Draft the week.** Ask once whether there is anything to focus on (a sale, an event, a new item); otherwise default to 3 to 5 posts.
   - Nothing made for this brand yet: `draft_first_post` with `count` 3 to 5.
   - The owner names something to promote: `generate_campaign`, passing the objective and angle in the owner's own words. If it returns an existing campaign and a choice, put that choice to the owner; only ask for a second one if they want it.
   - A campaign already exists: `create_post` for another batch.
   - The owner hands you exact wording: `create_adhoc_post`, used as written.
4. **Show the drafts.** Call `get_post` for each one, because `list_posts` shows only headlines. Show each image link as the picture itself. For each draft give the number, the channel, the caption and the suggested day. Ask which to keep and what to change.
5. **Make the changes.** Send the owner's words to `ask_for_changes`; it keeps the earlier version. If the whole idea is wrong, use `remake_post`. If a post is waiting on a photo, ask the owner to share one, save it with `upload_brand_image`, then place it with `attach_post_media`. If a draft says its words need the owner's OK before it goes further, read the words to the owner and call `approve_copy` only after they say so.
6. **Get the go-ahead, then schedule.** Ask which posts to schedule and on what days and times, in the owner's time zone (ask if you do not know it). Confirm the list back in one short message. After a clear yes, call `approve_post`, then `schedule_post` with the `connectionId` from `list_connections`. If Rebbel refuses, tell the owner its plain line and stop; do not work around it.
7. **Report.** Call `get_brand_brief`, and `list_posts` if you need the times. Tell the owner what is scheduled (channel, day and time), what is still waiting on them, and anything that needs their attention. Offer one next step.

## Good to know

- Channels: Facebook, Instagram, X, Threads, Bluesky, LinkedIn (personal profile) and Pinterest. TikTok posts are made in the Rebbel dashboard, not from chat.
- Posts here are text and photo posts.
- For pricing, plan limits or how to connect an account, call `search` and relay its answer and link. Never guess a number.
- Relay links the tools return exactly as given.
