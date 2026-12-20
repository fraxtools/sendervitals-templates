# Clay HTTP API Setup — Enrich B2B Domains with SenderVitals

Use **SenderVitals** inside Clay to audit every prospect's SPF, DMARC, DKIM, MX, MTA-STS, TLS, and security headers before burning expensive contact-verification credits—and pull verifiable technical hooks (`SPF_LOOKUP_LIMIT_EXCEEDED`, `DMARC_MISSING`, `SSL_EXPIRED`, `USES_ENTERPRISE_EMAIL_GATEWAY`) directly into your table.

- **Actor:** [SenderVitals on Apify](https://apify.com/frax-tools/sendervitals) (`frax-tools/sendervitals`)
- **Pricing:** `$0.006/domain` on Apify Free (`$4.20–$6.00 / 1,000 domains` with plan discounts). Invalid inputs and private IPs are never billed.

---

## Step 1: Add an HTTP API Enrichment Column in Clay

1. In your Clay table (assuming you have a column named **`Domain`**), click **Add column → Add enrichment → HTTP API**.
2. Configure the request:
   - **Method:** `POST`
   - **Endpoint:**
     ```
     https://api.apify.com/v2/acts/frax-tools~sendervitals/run-sync-get-dataset-items
     ```
   - **Headers:**
     | Key | Value |
     |---|---|
     | `Authorization` | `Bearer YOUR_APIFY_API_TOKEN` |
     | `Content-Type` | `application/json` |
   - **Body (JSON):**
     ```json
     {
       "domains": ["{{Domain}}"],
       "profile": "full",
       "includeHttpChecks": true,
       "includeAiFiles": true
     }
     ```
   *(Tip: for ultra-fast DNS-only enrichment without TLS/HTTP checks, set `"profile": "email_only"` and `"includeHttpChecks": false`.)*

3. **Optional — Run Conditions (save credits):**
   Set **Only run if:** `{{Domain}} is not empty`.

---

## Step 2: Extract Fields into Clean Clay Columns

The synchronous endpoint returns a 1-element JSON array (`[ { ... } ]`). Click any response cell in your HTTP API column → **Add as column** for these fields (or use Clay's dot-path):

| Clay Column Name | JSON Path | Example Value |
|---|---|---|
| **Overall Score** | `0.overallScore` | `96` |
| **Deliverability Score** | `0.deliverabilityScore` | `95` |
| **Email Provider** | `0.emailProvider` | `Google Workspace` / `Proofpoint` |
| **DMARC Policy** | `0.dmarcPolicy` | `reject` / `none` / `missing` |
| **SPF Status** | `0.spfStatus` | `valid` / `permerror` / `missing` |
| **SPF Lookups** | `0.spfLookupCount` | `6` (flag if `> 10`) |
| **TLS Days Left** | `0.tlsDaysRemaining` | `140` (negative = expired) |
| **Sales Triggers (Array)** | `0.salesTriggers` | `["DMARC_POLICY_NONE", "NO_MTA_STS"]` |
| **Sales Triggers (Flat Text)** | `0.salesTriggersText` *(v1.0.4+)* | `DMARC_POLICY_NONE, NO_MTA_STS` |
| **Primary Hook** | `0.primaryHook` *(v1.0.4+)* | `DMARC_POLICY_NONE` |
| **Outreach Priority** | `0.outreachPriority` *(v1.0.4+)* | `high` / `medium` / `low` |

---

## Step 3: Clay Formula Examples (Routing & Personalization)

### 1. Filter Out Dead Domains & Enterprise Gateways Before Contact Enrichment
Create a Formula column **`Safe to Enrich`**:
```javascript
{{Status}} !== "nxdomain" && !({{Sales Triggers}} || "").includes("NO_MX_RECORD")
```

Create a Formula column **`Enterprise Gateway?`**:
```javascript
({{Sales Triggers}} || "").includes("USES_ENTERPRISE_EMAIL_GATEWAY")
```
*(Route `Proofpoint` / `Mimecast` accounts to dedicated enterprise sequences or LinkedIn-first touches.)*

### 2. Generate a Clean Technical Hook for Claygent / OpenAI
Create a Formula column **`Deliverability Finding`**:
```javascript
{{Primary Hook}} === "SPF_LOOKUP_LIMIT_EXCEEDED"
  ? "Your SPF record exceeds the 10-DNS-lookup RFC 7208 limit (" + {{SPF Lookups}} + " lookups), causing SPF permerrors."
  : {{Primary Hook}} === "DMARC_MISSING"
    ? "Your domain has no DMARC record published, leaving it open to spoofing and spam-folder placement."
    : {{Primary Hook}} === "DMARC_POLICY_NONE"
      ? "Your DMARC record is still in p=none monitoring mode rather than quarantine/reject."
      : {{Primary Hook}} === "SSL_EXPIRED"
        ? "Your website TLS certificate appears expired (" + {{TLS Days Left}} + " days)."
        : ""
```

---

## Pro Tip: Batch Mode for 500+ Rows
Running 1 domain per Clay row is great for real-time enrichment. If you have a static list of 1,000+ domains, run them in **one batch** directly in [Apify Console](https://apify.com/frax-tools/sendervitals) (takes ~2 minutes total), export CSV (using the `overview` or `outreach` view), and upload to Clay—zero per-run overhead.
