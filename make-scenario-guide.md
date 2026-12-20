# Make.com Scenario Guide — Automated B2B Domain Auditing with SenderVitals

Connect [**SenderVitals**](https://apify.com/frax-tools/sendervitals) to **Make.com** to audit prospect or client domains automatically and route each result based on its `salesTriggers`.

---

## Architecture Overview

`Trigger (Google Sheets / Airtable / Webhook)` → `Apify: Run an Actor (or HTTP POST)` → `Iterator` → `Router (by salesTriggers)` → `CRM / Slack / Sheet Update`

---

## Step 1: Call SenderVitals from Make

You have two options—both work cleanly:

### Option A: Native Apify Module (Recommended)
1. Add the **Apify → Run an Actor** module.
2. Connect your Apify account (API token from *Apify Console → Settings → Integrations*).
3. Select Actor: **`frax-tools/sendervitals`** (Actor ID: `kbzftg7RZcsJHxRJx`).
4. Set **Run synchronously:** `Yes`.
5. **Input JSON:**
   ```json
   {
     "domains": ["{{1.domain}}"],
     "profile": "full",
     "includeHttpChecks": true,
     "includeAiFiles": true
   }
   ```
6. Follow it with **Apify → Get Dataset Items** using `{{2.defaultDatasetId}}`.

### Option B: Single HTTP Module (No Apify App Needed)
1. Add **HTTP → Make a request**.
2. **URL:** `https://api.apify.com/v2/acts/frax-tools~sendervitals/run-sync-get-dataset-items`
3. **Method:** `POST`
4. **Headers:** `Authorization: Bearer YOUR_APIFY_TOKEN`, `Content-Type: application/json`
5. **Body type:** `Raw` → **Content type:** `JSON (application/json)`
6. **Request content:**
   ```json
   {
     "domains": ["{{1.domain}}"],
     "profile": "full",
     "includeHttpChecks": true,
     "includeAiFiles": true
   }
   ```
7. Enable **Parse response:** `Yes`.

---

## Step 2: Add a Router on `salesTriggers`

Add a **Flow Control → Router** after the dataset item, and create 3 branches:

### Route 1: Critical Email / SSL Defect (High-Priority Outreach or MSP Alert)
- **Filter condition (OR):**
  - `salesTriggers` *(Array)* **Contains (case insensitive)** `SPF_LOOKUP_LIMIT_EXCEEDED`
  - `salesTriggers` **Contains** `DMARC_MISSING`
  - `salesTriggers` **Contains** `DMARC_POLICY_NONE`
  - `salesTriggers` **Contains** `SSL_EXPIRED`
  - `salesTriggers` **Contains** `SSL_EXPIRING_SOON`
- **Action:** Push to HubSpot/Pipedrive with `overallScore`, `primaryHook`, and `topIssues[1]`, or post a Slack alert for MSP teams.

### Route 2: Enterprise Email Gateway Detected (RevOps Segmentation)
- **Filter condition:**
  - `salesTriggers` **Contains** `USES_ENTERPRISE_EMAIL_GATEWAY`
- **Action:** Tag account as `Proofpoint/Mimecast` in CRM so outbound reps use enterprise-safe sequences.

### Route 3: Dead / Unreachable Domain (CRM Cleanup)
- **Filter condition (OR):**
  - `status` **Equal to** `nxdomain`
  - `salesTriggers` **Contains** `NO_MX_RECORD`
- **Action:** Mark row as `Skip Enrichment` in Google Sheets / Airtable to avoid wasting Apollo/Clay credits.
