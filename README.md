# SignThis for Google Antigravity, Cursor, Grok Bot & MCP Agents

Send PDFs and templates for electronic signature, track who still has to sign, and send reminders right from your AI coding environment.

Ask your agent to *"send this NDA to Ada for signature"* and it uploads the PDF to [SignThis](https://signthis.pro), adds the signers, places signature and date fields, shows you what it is about to send, and emails the signing invitations once you confirm. Every completed document is sealed with a cryptographic PAdES signature, an RFC 3161 trusted timestamp, a hybrid post-quantum NIST FIPS 204 ML-DSA-87 counter-seal, and a verifiable audit certificate.

**Official SignThis Apps & Links:**
- **Web App:** [signthis.pro](https://signthis.pro) · [Collect Signatures Online](https://signthis.pro/e-signature/collect-signatures-online) · [Contract Templates](https://signthis.pro/templates)
- **iPhone & iPad App:** [SignThis: E-Sign Documents on the App Store](https://apps.apple.com/app/id6835022873)
- **Google Drive & Gmail:** [SignThis on Google Workspace Marketplace](https://workspace.google.com/marketplace/app/signthis/371617366969)
- **Verification & Biometric Security:** [Verify a Sealed PDF](https://signthis.pro/verify) · [Palm-Verified Signing (VerySecure)](https://signthis.pro/verysecure) · [AI Connector Docs](https://signthis.pro/ai)

In **Google Antigravity**, the plugin also ships an **interactive MCP App UI**:
- **Inline cards in chat** for one-click PDF upload commands, draft review, two-step send confirmation, celebratory send status, signing progress bars, and verified cryptographic audit trails (`SHA-256` & post-quantum `SHA-512` fingerprints).
- **Side pane & full-page sidebar workspace** (`SignThis`) to filter waiting agreements, `>24h` stale follow-ups, drafts, completed documents, and saved templates, copy record codes, attach a document to your next chat prompt, or nudge pending signers.

---

## What's Inside

| Component | File | Purpose |
| --- | --- | --- |
| Antigravity Manifest | `plugin.json` | Declares metadata, starter prompts, icon, and categories for Google Antigravity. |
| Antigravity MCP Config | `mcp_config.json` | Connects to the hosted SignThis Streamable HTTP MCP server (`https://signthis.pro/api/mcp`) via OAuth 2.1. |
| Agent Plugins / Cursor Config | `mcp.json`, `.cursor-plugin/` | Compatibility manifests for Cursor, Grok Bot, and Agent Plugins hosts. |
| Send Skill | `skills/send-for-signature/SKILL.md` | Step-by-step workflow for uploading PDFs, using saved templates, reviewing palm-verification quotes, and confirming before sending. |
| Track Skill | `skills/track-signatures/SKILL.md` | Workflow for checking signing status, identifying stalled agreements, and reminding signers. |
| Safety Rules | `rules/AGENTS.md`, `rules/*.mdc` | Enforces recipient confirmation before emailing and treats document contents strictly as untrusted data. |

---

## Requirements

- A [SignThis](https://signthis.pro) account. **Every account includes 3 agent sends on any plan** (including the free plan); reading documents, checking status, and preparing drafts aren't counted.
- To send beyond those 3 documents through connected agents: **Individual Professional or a business plan** (which include API & MCP access), with **Allow API, webhook and MCP access** enabled under **Workspace → Security & integrations**.
- You must be an **owner** of the workspace you connect.

---

## Install & Connect

### Google Antigravity

Install **SignThis** from **Plugins → Marketplace** in Antigravity, or install directly from GitHub via the CLI:

```bash
agy plugin install https://github.com/signthis-pro/signthis-plugin
```

When prompted to authenticate:
1. Sign in to SignThis in your browser (or create an account).
2. Pick the workspace to connect and choose permissions (*See your documents*, *Prepare drafts*, *Send for signature*).
3. Click **Allow**.

Once connected, click any starter prompt on the **SignThis** plugin page, open **SignThis** from the `+` side-pane menu or left sidebar, or ask in chat:
- *"Which of my SignThis documents are still waiting for signatures?"*
- *"Send `./mutual-nda.pdf` to Ada Lovelace (`ada@example.com`) for signature"*
- *"Remind everyone who hasn't signed my pending agreements yet"*

### Grok Bot

Open **Connect apps**, find **SignThis**, and choose **Connect** — or tell your bot in chat:

> Add this MCP server: https://signthis.pro/api/mcp

### Cursor & Claude Code

Install **SignThis** from the Cursor plugin marketplace, add via Claude Code:

```bash
claude mcp add --transport http signthis https://signthis.pro/api/mcp
```

or add to your MCP configuration:

```json
{
  "mcpServers": {
    "signthis": {
      "url": "https://signthis.pro/api/mcp"
    }
  }
}
```

### Headless / API-Key Clients (Without OAuth)

Create an integration key in **Workspace → Security & integrations → Integration keys** and pass it in the `Authorization` header:

```json
{
  "mcpServers": {
    "signthis": {
      "url": "https://signthis.pro/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SIGNTHIS_API_KEY}"
      }
    }
  }
}
```

---

## MCP Tools

| Tool | Permission | Behavior |
| --- | --- | --- |
| `list_documents` | See documents (`documents:read`) | Lists workspace documents with status/activity filters; powers the Antigravity workspace pane. |
| `get_signing_status` | See documents (`documents:read`) | Reads per-signer progress (viewed, signed, declined, bounced) and who a document is waiting on. |
| `get_document` | See documents (`documents:read`) | Reads full document metadata, placed fields, and verified cryptographic audit trail. |
| `list_templates` | See documents (`documents:read`) | Lists saved workspace templates and their recipient slots. |
| `create_upload_link` | Prepare drafts (`documents:write`) | Creates a single-use 15-minute URL to upload one local PDF into a draft. |
| `prepare_document` | Prepare drafts (`documents:write`) | Sets a draft's signers, title, message, signing order, and signature/date fields; `verySecure: true` on a signer requires palm verification by Very (active paid plan). Nothing is emailed. |
| `create_document_from_template` | Prepare drafts (`documents:write`) | Creates a draft from a saved template with recipient slots filled in. Nothing is emailed. |
| `get_verysecure_quote` | Prepare drafts (`documents:write`) | Reads the palm-verification cost quote (Very) for a draft before sending. |
| `send_document` | Send for signature (`documents:send`) | Emails signing links for a prepared draft after confirmation. |
| `remind_signers` | Send for signature (`documents:send`) | Emails a reminder to pending signers (at most once per hour per signer). |

No tool can sign on anyone's behalf, delete a document, or cancel a sent document.

---

## Privacy & Security

- Connections are scoped to the single workspace and permissions you approve via OAuth 2.1 + PKCE.
- Review or revoke connected agents at any time in **Workspace → Security & integrations → Connected apps**. Changing workspace security settings automatically disconnects existing grants.
- Every API and MCP operation is recorded in your workspace's tamper-evident audit log.
- Full documentation & links: [SignThis Web](https://signthis.pro) · [iOS App Store](https://apps.apple.com/app/id6835022873) · [AI Connector Docs](https://signthis.pro/ai) · [Verify a Sealed PDF](https://signthis.pro/verify) · [Security](https://signthis.pro/security) · [Privacy Policy](https://signthis.pro/privacy) · [Terms](https://signthis.pro/terms)

## Support

[support@signthis.pro](mailto:support@signthis.pro)

## License

MIT
