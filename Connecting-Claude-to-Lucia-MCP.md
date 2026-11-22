Short guide for connecting Claude to the Lucia outreach MCP server. Proposed page content below.

---
# Part I: Claude CLI 

## Connect Claude to Lucia (MCP)

**You need:** Claude Desktop or Claude Code (CLI), and a Lucia dashboard account.

**Server URL (prod):** `https://mcp.luciaprotocol.com/mcp`

You sign in with your Lucia account through the browser (OAuth). You don't need an API key.

### Option A: Claude Code (CLI)

1. Add the server. `-s user` makes it available in every folder; leave it out to scope it to the current project only.
   ```bash
   claude mcp add --transport http -s user lucia-outreach https://mcp.luciaprotocol.com/mcp
   ```
2. Start Claude and authenticate:
   ```bash
   claude
   ```
   Type `/mcp`, select **lucia-outreach**, then **Authenticate**. A browser opens. Sign in to Lucia (email code) and approve access.
3. Start a fresh `claude` session so it picks up the tools.

> Authenticate from the terminal `/mcp` command. The Code tab in the desktop app can't complete the sign-in.

### Option B: Claude Desktop (chat)

1. **Settings → Connectors → Add custom connector**.
2. Name: `Lucia`. URL: `https://mcp.luciaprotocol.com/mcp`. Click **Add**.
3. Click **Connect**, sign in to Lucia in the browser, and approve.

On a Team/Enterprise plan, an org owner may need to add the connector first.

### Verify the connection

- **CLI:** `claude mcp list` should show `lucia-outreach: https://mcp.luciaprotocol.com/mcp (HTTP) - ✓ Connected`. Before you authenticate, it shows *Needs authentication*.
- **Desktop:** the Lucia connector shows as connected in Settings → Connectors, and its tools appear under the tools (+) menu in a chat.
- **Both:** ask Claude:
  > List my Lucia campaigns.

  Claude should call `list_campaigns` and return your workspace's campaigns. An empty list for a new workspace still counts as a working connection.

### What you can do

The server exposes these tools: `list_campaigns`, `create_campaign`, `campaign_results`, `pause_campaign`, `list_audiences`, `create_audience`, `import_contacts`, `draft_campaign`, `list_drafts`, `view_draft`, `request_approval`, `outreach_stats`, and others.

# Part II Claude Desktop

<img width="1056" height="828" alt="image" src="https://github.com/user-attachments/assets/c1c7190c-8a4f-4c2a-864f-5bb4187d0e04" />
