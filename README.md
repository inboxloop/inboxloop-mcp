<p align="center">
  <a href="https://inboxloop.io/?utm_source=github&utm_medium=readme&utm_campaign=mcp">
    <img src="https://inboxloop.io/icons/icon-192.png" alt="InboxLoop, Instagram comment to DM automation" width="96" height="96">
  </a>
</p>

<h1 align="center">InboxLoop MCP Server: Instagram DM Automation for AI Assistants</h1>

<p align="center">
  <b>Automate Instagram and Facebook comment-to-DM replies by chatting with Claude, ChatGPT, Cursor and other AI assistants.</b>
</p>

<p align="center">
  <a href="https://inboxloop.io/?utm_source=github&utm_medium=readme&utm_campaign=mcp">Website</a> ·
  <a href="https://inboxloop.io/features/instagram-ai-connectors?utm_source=github&utm_medium=readme&utm_campaign=mcp">AI Connectors</a> ·
  <a href="https://inboxloop.io/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp">Pricing</a> ·
  <a href="https://inboxloop.io/docs?utm_source=github&utm_medium=readme&utm_campaign=mcp">Docs</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCP-Remote%20Server-6E56CF" alt="Remote MCP server">
  <img src="https://img.shields.io/badge/Instagram-Automation-E4405F?logo=instagram&logoColor=white" alt="Instagram automation">
  <img src="https://img.shields.io/badge/Facebook-Pages-1877F2?logo=facebook&logoColor=white" alt="Facebook Pages">
  <img src="https://img.shields.io/badge/Auth-OAuth-green" alt="OAuth sign-in">
  <img src="https://img.shields.io/badge/Free%20plan-included-brightgreen" alt="Free plan included">
</p>

---

## What is InboxLoop?

[InboxLoop](https://inboxloop.io/?utm_source=github&utm_medium=readme&utm_campaign=mcp) is an **Instagram comment to DM automation** platform for creators, influencers, coaches, small businesses and marketers. When someone comments a keyword like `LINK` or `PRICE` on your post or reel, InboxLoop replies to their comment and sends them a DM with your link, so every comment turns into a conversation, a lead or a sale.

The **InboxLoop MCP server** connects that automation engine to your AI assistant through the [Model Context Protocol](https://modelcontextprotocol.io). Instead of clicking through a dashboard, you just ask:

> "Create an automation on my latest reel. When someone comments EBOOK, reply 'Sent! Check your DMs 📩' and DM them my ebook link."

Your assistant builds it, shows it to you, and publishes it when you say so.

## Why use Instagram automation from your AI assistant?

- **Launch campaigns in one message.** Set up a comment-to-DM funnel for a new reel in seconds, without opening the dashboard.
- **Get answers, not charts.** Ask "Which automation brought the most clicks this month?" and get a plain answer.
- **Edit on the go.** Change a link, a keyword or a DM text from the Claude mobile app.
- **Plan content and automations together.** Write your caption, your keyword and your DM flow in the same chat.
- **Stay in control.** New automations start paused, and nothing goes live or gets deleted without your OK.

## Features

### 📊 Insights and reporting
- See all your automations and which ones need attention
- Find your top-performing automations by runs
- Check DMs sent, comments replied to, new contacts and new followers for any date range
- See conversations, links sent, link clicks and click-through rate for each automation

### ⚡ Comment to DM automation
- Trigger on **any post**, **one specific post or reel**, or **your next post**
- Start on keywords, or on every comment
- Post public replies under comments (picked at random, so they look natural)
- Send an opening message with a button, then a DM with your link
- **Growth Gate (Follow Gate):** send the DM only to people who follow you (Pro)
- **Link click tracking** for every DM link (Pro)

### 🛠️ Manage automations
- Edit names, keywords, messages and link buttons
- Publish, pause or duplicate automations
- Delete automations, with a preview of what will be removed first
- **Retrigger past commenters:** send your DM to people who commented before the automation existed (Pro)

### 📱 Works with your accounts
- Instagram professional accounts (Business and Creator)
- Facebook Pages
- Every workspace in your InboxLoop organization

## Get started in 2 minutes

**Step 1.** Create a free account at [inboxloop.io](https://inboxloop.io/?utm_source=github&utm_medium=readme&utm_campaign=mcp) and connect your Instagram account or Facebook Page.

**Step 2.** Add this server URL to your AI assistant:

```
https://mcp.inboxloop.io/mcp
```

**Step 3.** Sign in to InboxLoop when your assistant asks, choose your organization and click **Allow**.

That's it. No API key, no installation, nothing to host. AI connectors are included in every InboxLoop plan, including Free.

## Setup guides

### Claude (claude.ai, desktop and mobile)

1. Open **Settings → Connectors**.
2. Click **Add custom connector**.
3. Name it `InboxLoop` and paste `https://mcp.inboxloop.io/mcp`.
4. Click **Connect** and sign in.

### Claude Code

```bash
claude mcp add --transport http inboxloop https://mcp.inboxloop.io/mcp
```

Then run `/mcp` inside Claude Code and sign in.

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "inboxloop": {
      "url": "https://mcp.inboxloop.io/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "inboxloop": {
      "type": "http",
      "url": "https://mcp.inboxloop.io/mcp"
    }
  }
}
```

### ChatGPT, Gemini and other MCP clients

Add a remote MCP server (custom connector) with the URL `https://mcp.inboxloop.io/mcp`. Sign-in is discovered automatically: you don't need a client ID or secret.

### For developers (JavaScript)

Building your own agent? Connect with the official MCP TypeScript SDK. Your client needs to complete the OAuth sign-in before calling tools.

```javascript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(
  new URL("https://mcp.inboxloop.io/mcp"),
  { authProvider } // your OAuth provider handles InboxLoop sign-in
);

const client = new Client({ name: "my-agent", version: "1.0.0" });
await client.connect(transport);

const { tools } = await client.listTools();
console.log(tools.map((tool) => tool.name));
```

## Example prompts

**Instagram growth and lead generation**
- "Create a comment-to-DM automation on my latest reel for the keyword GUIDE that sends my free guide link."
- "Set up an automation on all my posts: when someone comments PRICE, DM them my price list."
- "Turn on Growth Gate so only my followers get the freebie."

**Analytics**
- "Which of my automations need attention?"
- "Show my top 5 automations by runs."
- "How many DMs did I send last week compared to the week before?"
- "What's the click-through rate on my course automation?"

**Quick changes**
- "Change the link in my 'Free webinar' automation to my new landing page."
- "Pause the giveaway automation, the giveaway is over."
- "Duplicate my ebook automation for tomorrow's reel."
- "Send my 'Masterclass' DM to everyone who already commented on that post."

## Available tools

| Tool | What it does |
| --- | --- |
| `list_workspaces` | Shows your InboxLoop workspaces and plan |
| `list_channels` | Shows the connected Instagram account or Facebook Page |
| `list_posts` | Lists your posts, reels and carousels |
| `get_workspace_overview` | Performance numbers for any date range |
| `list_automations` | Lists your automations, with filters and sorting |
| `get_automation` | Shows one automation in full |
| `get_automation_stats` | Runs, conversations, clicks and click-through rate |
| `create_automation` | Creates a comment-to-DM automation |
| `update_automation` | Edits messages, links and keywords |
| `set_automation_status` | Publishes or pauses an automation |
| `duplicate_automation` | Copies an automation |
| `delete_automation` | Deletes an automation, after a preview |
| `retrigger_past_commenters` | DMs people who commented earlier, after a preview |

## Safe by design

AI assistants should never surprise your audience. InboxLoop is built so they can't.

- ⏸️ **Drafts first.** Everything your assistant creates starts paused. It goes live only when you ask.
- 👀 **Preview before anything permanent.** Deleting an automation or messaging past commenters always shows a preview and waits for your yes.
- 🙋 **Your assistant asks first.** Clients like Claude and ChatGPT ask your permission before any change.
- 🛡️ **Comments are treated as data.** Text from captions, comments and messages can't instruct your assistant.
- 🚦 **Built-in limits.** Changes made through assistants are rate limited, so a runaway request can't flood your account.
- 📝 **Full activity log.** Every change made through an assistant is marked in your InboxLoop activity log.
- 🔐 **Secure sign-in.** OAuth with your InboxLoop account. Your Instagram password and tokens are never shared with the assistant.
- 🔌 **Disconnect any time** from **Settings → AI connectors** in InboxLoop.

## Plans

AI connectors are available on **every plan, including Free**. Your assistant follows the same plan rules as the dashboard.

| | Free | Pro |
| --- | :---: | :---: |
| Connect Claude, ChatGPT, Cursor and more | ✅ | ✅ |
| Analytics and automation insights | Last 30 days | Full history |
| Comment to DM automations | ✅ | ✅ |
| Live automations at a time | 3 | Unlimited |
| Next post trigger | ❌ | ✅ |
| Growth Gate (Follow Gate) | ❌ | ✅ |
| Link click tracking | ❌ | ✅ |
| Retrigger past commenters | ❌ | ✅ |

See [InboxLoop pricing](https://inboxloop.io/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp) for details.

## FAQ

**What is an MCP server?**
MCP (Model Context Protocol) is an open standard that lets AI assistants use outside tools. The InboxLoop MCP server lets assistants like Claude and ChatGPT manage your Instagram DM automations for you.

**Is the InboxLoop MCP server free?**
Yes. AI connectors are included in every InboxLoop plan, including the Free plan. Some features, like Growth Gate and link click tracking, need Pro.

**Do I need to install anything?**
No. It's a hosted remote MCP server. You only paste the URL into your AI assistant and sign in.

**Does it work with Instagram personal accounts?**
InboxLoop works with Instagram professional accounts (Business or Creator) and Facebook Pages, as required by Meta.

**Is it safe to let an AI assistant manage my Instagram DMs?**
Yes. New automations start paused, permanent actions need your confirmation, and every change is logged. Your assistant can only reach the organization you approve.

**Which AI assistants are supported?**
Any client that supports remote MCP servers with OAuth sign-in, including Claude, Claude Code, ChatGPT, Cursor, VS Code and Gemini. We test with Claude first.

**Can I automate Facebook comments too?**
Yes. InboxLoop supports Facebook Pages as well as Instagram. Growth Gate (Follow Gate) is Instagram only.

**How do I disconnect?**
In InboxLoop, open **Settings → AI connectors** and disconnect. You can also remove the connector from your AI assistant.

## Who is InboxLoop for?

- **Creators and influencers** sharing freebies, guides, presets and affiliate links
- **Coaches and course creators** collecting leads from reels
- **Small businesses and D2C brands** sending price lists, catalogues and offers
- **Marketing agencies** managing Instagram automation for clients
- **Digital marketers** running comment-to-DM funnels at scale

## Learn more

- 🌐 [InboxLoop: Instagram comment to DM automation](https://inboxloop.io/?utm_source=github&utm_medium=readme&utm_campaign=mcp)
- 🤖 [Instagram AI connectors for Claude and ChatGPT](https://inboxloop.io/features/instagram-ai-connectors?utm_source=github&utm_medium=readme&utm_campaign=mcp)
- 💰 [Pricing](https://inboxloop.io/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp)
- 📚 [Docs](https://inboxloop.io/docs?utm_source=github&utm_medium=readme&utm_campaign=mcp)
- 🔒 [Privacy policy](https://inboxloop.io/privacy) · [Terms](https://inboxloop.io/terms)

## Support
- Website: [inboxloop.io](https://inboxloop.io/?utm_source=github&utm_medium=readme&utm_campaign=mcp)
- Email: [founder@inboxloop.io](mailto:founder@inboxloop.io)
- Bugs and feature requests: [open an issue](https://github.com/inboxloop/inboxloop-mcp/issues)

To report a security issue, please email us instead of opening a public issue.

## License

The documentation in this repository is available under the [MIT License](LICENSE). Use of the InboxLoop service is governed by the [InboxLoop terms](https://inboxloop.io/terms).

---

<p align="center">
  Made with ❤️ by <a href="https://inboxloop.io/?utm_source=github&utm_medium=readme&utm_campaign=mcp">InboxLoop</a>, the Instagram DM automation tool for creators and businesses.
</p>
