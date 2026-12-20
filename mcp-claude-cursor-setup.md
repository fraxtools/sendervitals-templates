# Apify MCP Setup — Use SenderVitals Inside Claude Desktop, Cursor & n8n AI Agents

[**SenderVitals**](https://apify.com/frax-tools/sendervitals) works directly as an **MCP (Model Context Protocol) tool** via Apify's official MCP server (`https://mcp.apify.com`), letting Claude, Cursor, or n8n AI Agents audit B2B domains on demand with deterministic DNS/TLS checks and zero hallucinated records.

---

## Option 1: Claude Desktop / Cursor (Remote MCP with Bearer Token)

Add this to your `claude_desktop_config.json` or Cursor `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "apify-sendervitals": {
      "url": "https://mcp.apify.com/?actors=frax-tools/sendervitals",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

*(If your MCP client uses OAuth instead of static headers, point it to `https://mcp.apify.com/?actors=frax-tools/sendervitals` and sign in with your Apify account when prompted.)*

---

## Option 2: Claude Desktop / Cursor via `npx` (Stdio Transport)

```json
{
  "mcpServers": {
    "apify-sendervitals": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "frax-tools/sendervitals"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Option 3: n8n AI Agent (MCP Client Tool Node)

1. In your n8n workflow, attach an **MCP Client Tool** node to your **AI Agent**.
2. **SSE / Streamable HTTP Endpoint:** `https://mcp.apify.com/?actors=frax-tools/sendervitals`
3. **Authentication:** Header Auth (`Authorization: Bearer YOUR_APIFY_API_TOKEN`).

---

## 3 Ready-to-Use Prompts

### 1. Pre-Call Deliverability & Security Audit (Sales / MSPs)
> "Run `frax-tools/sendervitals` with `profile: "full"` on `acme.com`, `globex.io`, and `initech.co`. Return a clean table with overall score, email provider, DMARC policy, SPF lookup count, TLS days remaining, and the #1 actionable technical hook for each domain."

### 2. RevOps List Hygiene Before Enrichment
> "Audit these 25 prospect domains with `frax-tools/sendervitals` (`profile: "email_only"`). Separate them into 3 buckets: (1) dead/no-MX domains to drop, (2) domains behind Proofpoint or Mimecast enterprise gateways, and (3) domains with broken SPF (>10 lookups) or missing/p=none DMARC."

### 3. AI Readiness & Security Posture Check
> "Use `frax-tools/sendervitals` on our top 10 competitors. Tell me which ones publish `/llms.txt`, which ones enforce `MTA-STS` and `HSTS`, and rank them by `securityHygieneScore`."
