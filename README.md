<a href="https://www.fdagent.app"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/wordmark-dark.svg"><img src="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/wordmark-light.svg" width="166" alt="FDAgent"></picture></a>

**Check a supplier, drug or device against FDA’s records and read the source behind each answer.**

**[Start free](https://www.fdagent.app)** · [Check a supplier](https://www.fdagent.app/supplier-check) · [MCP setup](#connect-your-app)

<a href="https://www.fdagent.app/#proof-answer"><picture><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/timeline-mobile-dark.webp"><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/timeline-mobile-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/timeline-dark.webp"><img src="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/timeline-light.webp" width="100%" alt="FDAgent’s example answer for the Paradise device. Its timeline shows trials, approvals, adverse event reports, a January 2026 recall and a July 2026 inspection."></picture></a>

## What can I ask?

- **Drug:** What does Zepbound’s boxed warning say?
- **Device:** What recalls has FDA reported for ReCor’s Paradise system?
- **Supplier:** What did FDA find at Baxter’s Round Lake site?
- **Form 483:** Where has FDA cited poor cleaning validation?
- **Trials:** Which Phase 3 trials of tirzepatide are recruiting?
- **Enforcement:** What warning letters and recalls did FDA post this week?

On the web, the **canvas** puts trials, approvals, inspections and recalls on a timeline beside your answer. Open a record there to check a citation. Pin evidence to a private **case** or share a case on Team.

## Connect your app

Use FDAgent in Claude, ChatGPT or another MCP client. Add a custom server at this address and sign in to FDAgent when prompted:

```text
https://www.fdagent.app/api/mcp
```

<details>
<summary><b>Claude</b></summary>

1. [Open the form with FDAgent’s address filled in](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FDAgent&connectorUrl=https%3A%2F%2Fwww.fdagent.app%2Fapi%2Fmcp). Or open [Connectors](https://claude.ai/customize/connectors), choose **+ Add → Add custom connector** and paste the address.
2. Click **Continue** and confirm the name is **FDAgent**. Choose **OAuth** and **Claude’s OAuth client (CIMD)**.
3. Click **Add**, then **Connect** if shown. Sign in to FDAgent and allow access.
4. In a new chat, choose **+ → Connectors** and turn on FDAgent.

Claude Free allows one custom connector. On Team or Enterprise, an owner can add it under **Organization settings → Connectors → Add → Custom → Web**. Each member then connects from their own Connectors page.

</details>

<details>
<summary><b>ChatGPT</b></summary>

Use ChatGPT on the web. Availability depends on your plan and workspace permissions.

1. Open [Plugins](https://chatgpt.com/plugins) and choose **+ → Add custom MCP server**.
2. Name it **FDAgent**. Under **Connection**, paste the address and choose **OAuth**.
3. Review the warning, check **I understand and want to continue** and select **Create as a plugin**.
4. Sign in to FDAgent and allow access. Review the tools and install the plugin.
5. Start a new chat, type **@** and select FDAgent.

</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --scope user \
  --transport http fdagent \
  https://www.fdagent.app/api/mcp
claude mcp login fdagent
```

The second command opens sign-in in your browser.

</details>

<details>
<summary><b>Codex</b></summary>

```bash
codex mcp add fdagent --url \
  https://www.fdagent.app/api/mcp
```

Follow the sign-in prompt. To sign in again later, run `codex mcp login fdagent`.

</details>

<details>
<summary><b>VS Code</b></summary>

1. In chat, select **Copilot** under **Session Target**.
2. From the Command Palette, run **Chat: Open Customizations** and select **MCP Servers**.
3. Under **User**, choose **Add Server → HTTP** and paste the address.
4. Enter `fdagent` as the server ID. Select **Global → Copilot Global**.
5. Review the trust request and sign in to FDAgent when prompted.

</details>

Start a question with “Ask FDAgent” to get a cited answer. Your 3 free questions are shared with the website.

## Check a supplier before an audit

[Compare up to 3 suppliers](https://www.fdagent.app/supplier-check) without an account. Enter names or FDA establishment identifiers (FEIs). [Company pages](https://www.fdagent.app/company) bring together all the sites linked to a company, even under different names.

See the first observation on FDA’s own page in [Baxter’s April 2026 Form 483](https://www.fdagent.app/form-483s/baxter-healthcare-corporation-2026-04-02-196306). Look up an [investigator](https://www.fdagent.app/investigators) to see which forms they signed. **Pro** adds citation comparisons, recurring topics and exports.

<a href="https://www.fdagent.app/form-483s/baxter-healthcare-corporation-2026-04-02-196306"><picture><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/form-483-mobile-dark.webp"><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/form-483-mobile-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/form-483-dark.webp"><img src="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/form-483-light.webp" width="100%" alt="Baxter Healthcare Corporation in Round Lake, Illinois. The April 2026 inspection summary appears beside FDA’s page with the start of Observation 1 highlighted."></picture></a>

## See what changed

Pick a day in **Today in FDA** to read new inspections, warning letters and recalls. Watch a [supplier list](https://www.fdagent.app/supplier-monitoring#example) for a Monday email when FDA posts new records for those sites. **Pro** adds PDF reports and Excel workbooks for the list.

<picture><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/today-mobile-dark.webp"><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/today-mobile-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/today-dark.webp"><img src="https://raw.githubusercontent.com/FDAgent/fdagent-mcp/main/images/today-light.webp" width="100%" alt="Today in FDA, December 31, 2026. The 30-day view shows new inspections, Form 483 citations, OAI outcomes, warning letters and recalls by day."></picture>

## What FDAgent reads

- **Sites:** FDA Data Dashboard inspections, Form 483s, warning letters, import alerts and EU inspection records from EudraGMDP.
- **Products:** Drugs@FDA, the Orange Book for drugs, the Purple Book for biologics, 510(k) clearances and device premarket approvals.
- **Safety:** FDA Enforcement Reports for recalls, FAERS for drug reports and MAUDE for device reports.
- **Research:** ClinicalTrials.gov studies and PubMed articles.

FDAgent is independent, not part of FDA. [How we source and match records](https://www.fdagent.app/methodology) · [Privacy](https://www.fdagent.app/privacy)

## Plans

**Free · $0**<br>3 questions in total across the website, connected apps and API. Weekly emails for up to 3 sites and 1 supplier list of up to 3 sites. No card needed.

**Pro · $40 a month**<br>Unlimited standard questions on the website, 10 Deep Research runs a day, unlimited watches and supplier lists of up to 100 sites each. Includes Form 483s obtained under FOIA that are not in FDA’s public reading room.

**Team · $249 a month**<br>Pro for 5 people, including the owner, with shared cases and one bill. Each person gets 10 Deep Research runs a day.

**Connected apps and API**<br>A question gets a cited answer from FDAgent. A lookup reads records directly. Paid allowances renew monthly and are pooled on Team.

| Plan | Questions | Lookups |
| :--- | :--- | :--- |
| Free | 3 in total | None |
| Pro | 1,000 | 25,000 |
| Team | 5,000 | 125,000 |

[Compare plans](https://www.fdagent.app/#pricing) · [Overage charges](https://www.fdagent.app/docs/api#overage-and-the-cap)

## For developers

- **MCP:** Remote Streamable HTTP at `https://www.fdagent.app/api/mcp`. Registry name: `app.fdagent/fdagent`.
- **Sign-in:** OAuth with client ID metadata documents (CIMD), without dynamic client registration. For other clients, [connect with an API key](https://www.fdagent.app/docs/api#add-the-server-with-a-key).
- **REST:** `https://www.fdagent.app/api/v1` with an API key. [API reference](https://www.fdagent.app/docs/api) · [MCP tools and limits](https://www.fdagent.app/docs/api#mcp)
