# Rebbel AI for Claude

Rebbel AI is an AI marketing agent and AI social media manager for small businesses. It learns your brand from your website and keeps posts ready in your voice. From Claude you review them, ask for changes, and schedule the ones you pick to Facebook, Instagram, X, Threads, Bluesky, LinkedIn (personal profile) and Pinterest. TikTok and YouTube Shorts are made in the Rebbel dashboard. Nothing goes out until you say so.

This plugin bundles two things: the Rebbel connector and one skill, `posts`, that walks Claude through reviewing, changing and scheduling your posts.

## Install

**Claude (chat and Cowork):** open Customize, then Plugins, find Rebbel under Discover, and add it. Open the plugin's Connectors tab, connect Rebbel, and sign in with your Rebbel account. A free account needs no credit card.

**Claude Code:** run `/plugin directory`, install Rebbel, then run `/mcp`, choose `rebbel`, and sign in.

On Claude Team and Enterprise, an Owner adds the connector for the organization first, and each person then signs in with their own account. If you already added the Rebbel connector on its own, the plugin uses the same server, so you will see one set of tools.

## What you can ask

- "Set up a brand from my website, rebbel.ai"
- "What posts do you have ready for me?"
- "Make the second one shorter and use a different photo"
- "Launch a campaign for our fall menu"
- "Schedule the Friday post"
- "How did last week's posts do?"

## What the posts skill does

1. Finds your brand, or sets one up from your website.
2. Checks which of your accounts are connected.
3. Shows you the posts Rebbel has ready, in your brand's voice, so you can pick, change or skip each one.
4. Makes a new post only when you ask for one.
5. Schedules only the posts you say yes to, on the days you choose.
6. Tells you what is scheduled and what is still waiting on you.

Claude will not schedule or post anything without your clear go-ahead, will not make up facts about your business, and will ask you for a photo when a post needs one.

## Data and privacy

The plugin itself runs no code, stores nothing and has no hooks or scripts. It contains a skill (plain text instructions) and a connector setting that points Claude at Rebbel's server, `https://app.rebbel.io/api/mcp`. When you ask Claude to work on your marketing, the details of that request (your website address, post text and photos you share, the accounts you connect) go to your Rebbel account over that connection. The plugin sends data nowhere else; Rebbel itself posts to the accounts you connected, and only when you say so. You sign in with OAuth, and the plugin holds no passwords or keys. Rebbel's [privacy policy](https://rebbel.ai/privacy) and [terms](https://rebbel.ai/terms) apply. To remove access, disconnect Rebbel in Customize, then Connectors.

## Help

- Guide: [rebbel.ai/mcp/claude](https://rebbel.ai/mcp/claude)
- Support: [rebbel.ai/support](https://rebbel.ai/support) or support@rebbel.io

## License

MIT, see `LICENSE`.
