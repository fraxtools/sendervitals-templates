# SenderVitals Integrations, Templates & B2B Deliverability Study

Ready-to-import workflows, copy-paste integration guides, and an open 229-domain B2B SaaS deliverability benchmark for [**SenderVitals on Apify**](https://apify.com/frax-tools/sendervitals) — the deterministic bulk B2B email deliverability (SPF, DMARC, DKIM, MX, MTA-STS, BIMI), TLS/SSL, HTTP security headers, and AI-readiness (`/llms.txt`, `security.txt`) auditor with 19 machine-readable `salesTriggers`.

[![Apify Actor](https://img.shields.io/badge/Apify-SenderVitals-00B37E?style=for-the-badge)](https://apify.com/frax-tools/sendervitals)

---

## Templates & Integration Guides

| File | Platform | Use Case |
|---|---|---|
| [`n8n-cold-email-sales-triggers.json`](./n8n-cold-email-sales-triggers.json) | **n8n** | **Cold Email Lead Enrichment:** Bulk SPF, DMARC & SSL audit from Google Sheets with async polling, `outreachPriority` hooks, and zero duplicate rows. |
| [`n8n-msp-ssl-dmarc-watchdog.json`](./n8n-msp-ssl-dmarc-watchdog.json) | **n8n** | **Weekly MSP Domain Monitor:** Audits client domains every week and sends one grouped Slack/Email digest for expiring SSL, broken SPF, or missing DMARC (zero noise when healthy). |
| [`clay-http-api-setup.md`](./clay-http-api-setup.md) | **Clay** | Copy-paste HTTP API column config, JSON paths, and Clay formulas to filter dead domains, flag Proofpoint/Mimecast gateways, and generate technical outreach hooks. |
| [`make-scenario-guide.md`](./make-scenario-guide.md) | **Make.com** | Native Apify module + HTTP module setup with a 3-branch Router on `salesTriggers`. |
| [`mcp-claude-cursor-setup.md`](./mcp-claude-cursor-setup.md) | **MCP (Claude / Cursor / n8n AI)** | Plug SenderVitals into Claude Desktop, Cursor, or n8n AI Agents via `mcp.apify.com` + 3 ready-to-run prompts. |

---

## Open Benchmark: 229 B2B SaaS Domains Audited (0% PII)

We audited 230 public B2B SaaS domains (229 valid) using SenderVitals v1.0.4. Full methodology, stats, and dataset summary are in [`study-report.md`](./study-report.md) and [`study-stats.json`](./study-stats.json).

- **72.8%** publish `/llms.txt` — outpacing **CAA (47.6%)**, `security.txt` (**44.7%**), **BIMI (36.2%)**, **DNSSEC (20.1%)**, and **MTA-STS (9.6%)**.
- **19.7%** have at least one critical deliverability or security gap (**5.7%** missing DMARC or `p=none`, **3.5%** broken SPF, **11.3%** missing HSTS).
- **11.4%** sit behind Proofpoint or Mimecast secure email gateways.

![Email Posture across 229 B2B SaaS Domains](./chart-1-email-posture.png)

---

## Quick Start (cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/frax-tools~sendervitals/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "domains": ["stripe.com", "expired.badssl.com"],
    "profile": "full",
    "includeHttpChecks": true,
    "includeAiFiles": true
  }'
```

## Pricing & Privacy

- **Pay-Per-Event:** From **$4.20 to $6.00 per 1,000 audited domains** (free to test with Apify's $5/month platform credit — ~830 domains).
- **Fair billing:** Invalid inputs, duplicate entries, and blocked private IPs are **never billed**.
- **0% PII:** Audits only public domain-level DNS, TLS, and HTTP metadata; email local parts and URL query strings are automatically masked.

## Links

- **Apify Store:** [https://apify.com/frax-tools/sendervitals](https://apify.com/frax-tools/sendervitals)
- **Support / Feedback:** `frax.tools@gmail.com`
