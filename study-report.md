# State of B2B SaaS Email Deliverability, TLS & AI Readiness (December 2026)

**Sample:** 230 curated public B2B SaaS, developer tools, fintech, GTM, and cloud infrastructure root domains audited on **December 20, 2026** using [**SenderVitals**](https://apify.com/frax-tools/sendervitals) (`profile: "full"`, `includeHttpChecks: true`, `includeAiFiles: true`, 0% PII).  
**Valid live domains analyzed:** **229** (204 `ok`, 25 `partial`; 1 domain returned `nxdomain`: `chili-piper.com`).

---

## Executive Summary — Headline Findings

1. **Top B2B SaaS domains score well on average (`91.6 / 100`, median `94`), yet 19.7% (45 of 229) still carry at least one core email or web security defect** (`DMARC_MISSING`, `DMARC_POLICY_NONE`, `DMARC_NO_RUA_REPORTING`, `SPF_LOOKUP_LIMIT_EXCEEDED`, `SPF_MISSING`, `SPF_MULTIPLE_RECORDS`, `NO_HSTS`, `NO_MX_RECORD`, or unreachable HTTP).
2. **More B2B SaaS companies publish `/llms.txt` (72.8%) than enforce `CAA` (47.6%), `security.txt` (44.7%), `BIMI` (36.2%), `DNSSEC` (20.1%), or `MTA-STS` (9.6%).** AI agent readiness has overtaken classic DNS and SMTP hardening across the SaaS industry.
3. **5.7% (13 of 229) still have missing (1.7%) or unenforced `p=none` (3.9%) DMARC**, and **4.8% (11)** lack DMARC aggregate reporting (`rua=`).
4. **3.5% (8 of 229) have broken SPF**, led by **2.6% (6)** with RFC 7208 `permerror` (**2.2% / 5** exceeding the 10-DNS-lookup limit), **0.9% (2)** missing SPF entirely, and **0.4% (1)** publishing multiple SPF records.
5. **90.4% (207 of 229) do not enforce MTA-STS** (inbound SMTP TLS downgrade protection), making `NO_MTA_STS` the single most common hygiene gap even among well-funded SaaS unicorns.
6. **1 in 9 B2B SaaS domains (11.4% — 26 of 229) sits behind an enterprise email security gateway** (**10.0% / 23** Proofpoint + **1.3% / 3** Mimecast), while **82.1% (188)** run Google Workspace and only **2.2% (5)** run Microsoft 365 directly.

---

## 1. Email, Security & AI Posture Adoption

![B2B SaaS Email, Security & AI Posture](./chart-1-email-posture.png)

| Control / Signal | Present / Valid | Missing / Failing | Checked (n) |
|---|---:|---:|---:|
| **Valid SPF (≤10 lookups)** | 221 (96.5%) | 8 (3.5%) | 229 |
| **DMARC Enforced (`quarantine` or `reject`)** | 216 (94.3%) | 13 (5.7%) | 229 |
| **Common DKIM Selector Found** | 216 (94.3%) | 13 (5.7%) | 229 |
| **HSTS Header Enabled** | 196 (88.7%) | 25 (11.3%) | 221 |
| **Publishes `/llms.txt` (AI Agents)** | 166 (72.8%) | 62 (27.2%) | 228 |
| **CAA DNS Record Present** | 109 (47.6%) | 120 (52.4%) | 229 |
| **Publishes `security.txt`** | 102 (44.7%) | 126 (55.3%) | 228 |
| **BIMI Record Present** | 83 (36.2%) | 146 (63.8%) | 229 |
| **DNSSEC Signed (`secure`)** | 46 (20.1%) | 183 (79.9%) | 229 |
| **MTA-STS Enforced (SMTP TLS)** | 22 (9.6%) | 207 (90.4%) | 229 |

### DMARC Breakdown (n = 229)
- `p=reject`: **142 (62.0%)**
- `p=quarantine`: **74 (32.3%)**
- `p=none`: **9 (3.9%)**
- `missing`: **4 (1.7%)**

### SPF Breakdown (n = 229)
- `valid`: **221 (96.5%)**
- `permerror`: **6 (2.6%)** — including **5 (2.2%)** with `SPF_LOOKUP_LIMIT_EXCEEDED` (>10 DNS lookups) and **1 (0.4%)** with `SPF_MULTIPLE_RECORDS`
- `missing`: **2 (0.9%)**

### Overall Score Distribution (n = 229)
- **Average:** `91.6 / 100` | **Median:** `94` | **Range:** `15 – 100`
- `90–100`: **191 (83.4%)**
- `75–89`: **32 (14.0%)**
- `60–74`: **3 (1.3%)**
- `40–59`: **1 (0.4%)**
- `0–39`: **2 (0.9%)**

---

## 2. Inbound Email Provider & Enterprise Gateway Distribution

![Inbound Email Providers Across 229 B2B SaaS Domains](./chart-2-providers.png)

| Detected Inbound Provider | Domains | Share |
|---|---:|---:|
| **Google Workspace** | 188 | 82.1% |
| **Proofpoint** *(Enterprise Gateway)* | 23 | 10.0% |
| **Self-hosted / Custom** | 7 | 3.1% |
| **Microsoft 365** | 5 | 2.2% |
| **Mimecast** *(Enterprise Gateway)* | 3 | 1.3% |
| **None (No MX)** | 3 | 1.3% |

**Why this matters for RevOps & Outbound teams:** 11.4% of SaaS targets sit behind Proofpoint or Mimecast. Detecting `USES_ENTERPRISE_EMAIL_GATEWAY` and `NO_MX_RECORD` at **$0.006/domain** before burning Clay/Apollo contact-enrichment credits lets outbound teams route enterprise-gateway accounts to dedicated sequences (or LinkedIn-first touches) and drop dead domains automatically.

---

## 3. Most Frequent Actionable Sales Triggers

![Most Frequent Actionable Sales Triggers](./chart-3-top-triggers.png)

| Trigger Code | Domains | Share (n=229) | Commercial Use Case |
|---|---:|---:|---|
| `NO_MTA_STS` | 204 | 89.1% | Security hardening upsell for MSPs & deliverability consultants |
| `NO_SECURITY_TXT` | 106 | 46.3% | Lightweight web/security hygiene outreach |
| `NO_HSTS` | 25 | 10.9% | Web security & TLS hardening pitch |
| `DMARC_NO_RUA_REPORTING` | 11 | 4.8% | Blind DMARC deployment — no visibility into spoofing or bounces |
| `DMARC_POLICY_NONE` | 9 | 3.9% | DMARC monitoring-only — ready for enforcement remediation |
| `SPF_LOOKUP_LIMIT_EXCEEDED` | 5 | 2.2% | High-urgency deliverability bug (RFC 7208 permerror breaks SPF) |
| `DMARC_MISSING` | 4 | 1.7% | Critical spoofing & inbox-placement gap |
| `NO_MX_RECORD` | 3 | 1.3% | CRM hygiene — exclude before spending enrichment credits |
| `SPF_MISSING` | 2 | 0.9% | Critical sender authentication gap |

*Informational triggers also detected:* `USES_GOOGLE_WORKSPACE` (188 / 82.1%), `HAS_LLMS_TXT` (166 / 72.5%), `USES_ENTERPRISE_EMAIL_GATEWAY` (26 / 11.4%), `USES_MICROSOFT_365` (5 / 2.2%).

---

## Methodology & Reproducibility

- **Tool:** [SenderVitals on Apify](https://apify.com/frax-tools/sendervitals) (Actor ID: `kbzftg7RZcsJHxRJx`).
- **Date:** December 20, 2026.
- **Privacy:** 0% PII — only public root corporate domains (`domains.json`), public DNS/TLS/HTTP metadata, and aggregate statistics.
- **Run Your Own List:** Audit 1,000 prospect or client domains for **$4.20–$6.00** (or try free with Apify's $5 monthly credit) at [apify.com/frax-tools/sendervitals](https://apify.com/frax-tools/sendervitals).
