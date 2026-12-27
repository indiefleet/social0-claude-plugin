# Social0 for Claude

Draft, schedule and publish social media posts from Claude. Social0 posts to Instagram, TikTok, LinkedIn, X, YouTube, Facebook Pages, Threads, Pinterest, Bluesky and Mastodon.

## What it does

Claude saves posts as drafts, shows you the exact text and accounts, and waits for your approval before scheduling or publishing. You can also:

- Plan a week of posts with a different caption for each network
- Work in a separate workspace for each client or team
- See which posts and platforms performed best
- Find out why a post failed
- Read comments and direct messages, and reply after you confirm the wording

## Try it

- "Turn this article into drafts for LinkedIn, X and Threads. Don't publish anything."
- "Show me every draft waiting for approval."
- "Schedule drafts 1 and 3 for Tuesday at 9 AM."
- "Why did yesterday's Instagram post fail?"

## Setup

1. Create an account at [social0.app](https://social0.app) and connect your social accounts.
2. Install this plugin. In Claude Code, run these two commands:

   ```
   /plugin marketplace add indiefleet/social0-claude-plugin
   /plugin install social0@social0
   ```

3. Sign in to Social0 when Claude asks. In Claude Code, run `/mcp` and choose Social0.

The free plan includes 3 connected accounts and 10 posts in total. See [pricing](https://social0.app/pricing) for paid plans.

## What it connects to

The plugin contains one skill (text instructions) and one remote MCP server, `https://mcp.social0.app/mcp`. It runs no local code, hooks or scripts.

Captions, media and post settings you use are sent to Social0, which sends approved posts to the networks you connected. You sign in with OAuth, and Claude never sees your social media passwords. Read the [privacy policy](https://social0.app/privacy).

## Good to know

Drafts are a review step, not a lock: the same connection can publish, so check what Claude asks to run. To get a client's sign-off, open the draft in the Social0 dashboard and create an [approval link](https://docs.social0.app/docs/dashboard/approvals), available on the Agency plan.

## Support

[Documentation](https://docs.social0.app/docs/mcp) · support@social0.app
