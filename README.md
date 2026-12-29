# FDAgent connector

Ask questions about public FDA records on drugs, biologics and medical devices, such as inspections, Form 483s, warning letters and recalls, and get answers that cite their sources (FDAgent account needed).

FDAgent is an independent service. It isn't part of FDA, and FDA doesn't endorse it.

This page shows how to add FDAgent to your AI app yourself. The address is the same for every app:

```text
https://www.fdagent.app/api/mcp
```

It's a remote MCP server (Streamable HTTP) that you sign in to with OAuth.

## What you need

An FDAgent account. Your app opens our sign-in page when it connects, and you can create an account there with an email address or Google. You don't need an API key.

- **Free:** 3 questions to FDAgent's research agent. They're the same 3 you have on the website.
- **Pro and Team:** ask questions, and look up records directly.

Prices, monthly allowances and the cost of extra use are on [our pricing page](https://www.fdagent.app/#pricing).

## Set it up

### Claude (web or desktop)

On a personal plan, [this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FDAgent&connectorUrl=https%3A%2F%2Fwww.fdagent.app%2Fapi%2Fmcp) opens Claude's form with the address filled in. Click **Continue** and go on from step 3. To do it by hand:

1. Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors). Click **+ Add**, then **Add custom connector**.
2. Paste the address and click **Continue**. Check that the name is FDAgent.
3. Leave the sign-in method on **OAuth** and the client on **Claude's OAuth client (CIMD)**. Click **Add**, then **Connect** if Claude shows it.
4. Sign in to FDAgent and allow access.
5. In a new chat, click **+**, then **Connectors**, and check that FDAgent is on.

On a Team or Enterprise plan, an Owner adds it first, in Organization settings > Connectors. Each member then clicks **Connect** on their own connectors page. Claude's Free plan allows one custom connector.

### ChatGPT (web)

Not every ChatGPT plan allows custom servers. In a company workspace, an admin may have to add it.

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins). Click the plus button, then **Add custom MCP server**.
2. Name it FDAgent. Under **Connection**, paste the address, and set authentication to **OAuth**.
3. Tick **I understand and want to continue**, then click **Create as a plugin**.
4. Sign in to FDAgent and allow access.
5. Install the plugin. In a new chat, type **@** and pick FDAgent.

### Claude Code

```bash
claude mcp add --scope user --transport http fdagent https://www.fdagent.app/api/mcp
claude mcp login fdagent
```

The second command opens our sign-in page in your browser.

### Codex

```bash
codex mcp add fdagent --url https://www.fdagent.app/api/mcp
```

This opens our sign-in page in your browser. To sign in again later, run `codex mcp login fdagent`.

### VS Code (GitHub Copilot)

1. In the chat, select **Copilot** in the Session Target dropdown.
2. Run **Chat: Open Customizations** from the Command Palette and select **MCP Servers**.
3. In the User group, select **Add Server** (+), choose **HTTP** and paste the address.
4. Enter `fdagent` as the server ID, then select **Global** and **Copilot Global**.
5. Sign in to FDAgent when VS Code asks.

### Another app

The address works in any app that supports MCP sign-in with client ID metadata documents. If yours doesn't, [connect with an API key](https://www.fdagent.app/docs/api#add-the-server-with-a-key) instead.

## Questions to try

With any account (each uses one of your questions):

- Ask FDAgent when Keytruda was first approved, and its BLA number.
- Ask FDAgent when FDA first approved Litfulo, who holds the application, and which Phase 3 trials are recruiting.

With Pro or Team:

- What has FDA found at Catalent's plant in Bloomington, Indiana?
- Show recent Form 483 observations about cleaning validation, with the firm and date.
- Use FDAgent to find warning letters that mention nitrosamine.
- Which Masimo devices has FDA cleared through 510(k) since January 2025?

## Links

- Website: [www.fdagent.app](https://www.fdagent.app)
- Privacy, including what we keep when you connect an app: [www.fdagent.app/privacy](https://www.fdagent.app/privacy)
