<a href="https://www.fdagent.app"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/header-dark.svg"><img src="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/header-light.svg" width="312" alt="FDAgent. Answers from FDA's public records, with the source. For quality, regulatory and sourcing teams."></picture></a><a href="https://www.fdagent.app/facility/1416980"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/answer-dark.svg"><img src="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/answer-light.svg" width="510" alt="Sample AI answer. Question: What did FDA flag twice at Baxter's Round Lake plant? Answer: In 2024, inspectors flagged a shared locker room for antibiotic and other drug operations [1]. FDA cited contamination controls in April 2026 [2] and again flagged inadequate separation in its September warning letter [3]. Last three inspections: August 2024, drugs, OAI. November 2025, biologics, VAI. April 2026, drugs, OAI. Sources: [1] Site and FOIA 483, [2] April citations, [3] Warning letter. Checked December 28, 2026."></picture></a>

<details>
<summary><b>Read this sample answer as text</b>, with links to its three records</summary>
<p></p>

**What did FDA flag twice at Baxter's Round Lake plant?**

In 2024, inspectors flagged a shared locker room for antibiotic and other drug operations [\[1\]](https://www.fdagent.app/facility/1416980#inspection-2024-08-01). FDA cited contamination controls in April 2026 [\[2\]](https://www.fdagent.app/form-483s/baxter-healthcare-corporation-2026-04-02-196306) and again flagged inadequate separation in its September warning letter [\[3\]](https://www.fdagent.app/warning-letters/baxter-international-inc-733231-09292026).

| Last three inspections [\[1\]](https://www.fdagent.app/facility/1416980#inspection-2024-08-01) | Result |
| :--- | :--- |
| Aug 2024, Drugs | OAI |
| Nov 2025, Biologics | VAI |
| Apr 2026, Drugs | OAI |

OAI: official action indicated. VAI: voluntary action indicated.

- [\[1\] Site + FOIA 483](https://www.fdagent.app/facility/1416980#inspection-2024-08-01)
- [\[2\] April citations](https://www.fdagent.app/form-483s/baxter-healthcare-corporation-2026-04-02-196306)
- [\[3\] Warning letter](https://www.fdagent.app/warning-letters/baxter-international-inc-733231-09292026)

</details>

**Ask about FDA's public records in Claude, ChatGPT and other AI apps.**

FDAgent covers inspections, Form 483s, warning letters, recalls, approvals and device clearances for drugs, biologics and medical devices. It's independent and isn't part of FDA. A free account includes 3 questions in all, and [paid plans](#free-pro-and-team) start at $40 a month.

## Add FDAgent to your app
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-fdagent-fdagent-mcp-9cf8996b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-fdagent-fdagent-mcp-9cf8996b)


Click the arrow beside your app to see every step. This is the address to paste when a step asks for it:

```text
https://www.fdagent.app/api/mcp
```

<details>
<summary><b>Claude</b>: <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FDAgent&connectorUrl=https%3A%2F%2Fwww.fdagent.app%2Fapi%2Fmcp">add it with this link</a></summary>
<p></p>

The link opens Claude's form with the address filled in. It's for a personal plan, in a browser on your computer. Click **Continue** and go on from step 3. To do it by hand:

1. Open [Connectors](https://claude.ai/customize/connectors). Click **+ Add**, then **Add custom connector**.
2. Paste the address and click **Continue**. Check that the name is FDAgent.
3. Keep the sign-in settings Claude filled in. Click **Add**, then **Connect** if Claude shows it.
4. Sign in to FDAgent and allow access.
5. In a new chat, click **+**, then **Connectors**, and check that FDAgent is on.

On a Team or Enterprise plan, an Owner first adds it in Organization settings > Connectors. Each member then clicks **Connect** on their own connectors page. Claude's Free plan allows one custom connector.

</details>

<details>
<summary><b>ChatGPT</b>: add it on the <a href="https://chatgpt.com/plugins">Plugins page</a></summary>
<p></p>

This works on the web. Not every ChatGPT plan allows custom servers, and in a company workspace an admin may have to add it.

1. Open [Plugins](https://chatgpt.com/plugins). Click the plus button, then **Add custom MCP server**.
2. Name it FDAgent. Under **Connection**, paste the address, and set authentication to **OAuth**.
3. Tick **I understand and want to continue**, then click **Create as a plugin**.
4. Sign in to FDAgent and allow access.
5. Install the plugin. In a new chat, type **@** and pick FDAgent.

</details>

<details>
<summary><b>Claude Code</b>: run two commands</summary>
<p></p>

```bash
claude mcp add --scope user --transport http fdagent https://www.fdagent.app/api/mcp
claude mcp login fdagent
```

The second one opens FDAgent's sign-in page in your browser.

</details>

<details>
<summary><b>Codex</b>: run one command</summary>
<p></p>

```bash
codex mcp add fdagent --url https://www.fdagent.app/api/mcp
```

It opens FDAgent's sign-in page in your browser. To sign in again later, run `codex mcp login fdagent`.

</details>

<details>
<summary><b>VS Code</b>: add it to GitHub Copilot</summary>
<p></p>

1. In the chat, select **Copilot** in the Session Target dropdown.
2. Run **Chat: Open Customizations** from the Command Palette and select **MCP Servers**.
3. In the User group, select **Add Server** (+), choose **HTTP** and paste the address.
4. Enter `fdagent` as the server ID, then select **Global** and **Copilot Global**.
5. Sign in to FDAgent when VS Code asks.

</details>

The first time you connect, you sign in to FDAgent or create a free account. Using another app? See [For developers](#for-developers).

## Questions to try

| To | Ask |
| :--- | :--- |
| Check a supplier's plant | What has FDA found at Catalent's plant in Bloomington, Indiana? |
| Search Form 483s | Show recent Form 483 observations about cleaning validation, with the firm and date. |
| Find warning letters | Find warning letters that mention nitrosamine. |
| Follow device clearances | Which Masimo devices has FDA cleared through 510(k) since January 2025? |
| Combine sources | When did FDA first approve Litfulo, who holds the application, and which Phase 3 trials are recruiting? |

On a free account, start your message with "Ask FDAgent", so your app asks one of your 3 questions instead of trying a lookup, which needs Pro or Team.

## Free, Pro and Team

A question goes to FDAgent's research agent, which writes an answer with its sources. A lookup lets your app read the records itself.

| Plan | Questions | Lookups |
| :--- | :--- | :--- |
| **Free** | 3 in all, shared with the website | None |
| **Pro**, $40 a month | 1,000 a month | 25,000 a month |
| **Team**, $249 a month for 5 people | 5,000 a month, shared | 125,000 a month, shared |

The [pricing page](https://www.fdagent.app/#pricing) shows what else each plan includes.

## For developers

- **Connection:** a remote MCP server over Streamable HTTP
- **Sign-in:** OAuth with client ID metadata documents (CIMD), without dynamic client registration
- **Apps that can't sign in that way:** [use an API key](https://www.fdagent.app/docs/api#add-the-server-with-a-key)
- **Tools and limits:** [API docs](https://www.fdagent.app/docs/api#mcp)
- **MCP Registry name:** `app.fdagent/fdagent`

## About FDAgent

- [www.fdagent.app](https://www.fdagent.app)
- [Privacy policy](https://www.fdagent.app/privacy)
