# AI Customer Support & Ticket Triage Agent (`n8n` + `Gemini` + `Salesforce` + `Airtable` + `Slack`)

An end-to-end, production-hardened customer support automation pipeline built in **n8n**. When a support ticket arrives via webhook, the workflow normalizes the payload, queries **Salesforce CRM** to identify VIP enterprise accounts (`Account.Rating = Hot`), uses **Google Gemini** to classify category, priority, and sentiment while drafting a tailored response, upserts an audit record in **Airtable**, creates a deduplicated **Salesforce Case** with a custom `AI_Draft_Response__c` field, and routes urgent or VIP tickets to **Slack** (`#support-escalations`) while keeping standard inquiries noise-free.

---

## System Architecture

![n8n AI Support Triage Architecture](screenshots/01-n8n-ai-support-ticket-triage-architecture.png)

### Four-Stage Pipeline Breakdown

1. **Webhook Intake & Input Normalization (`POST /inbound-support-triage`)**
   * Strips HTML tags, normalizes email casing and whitespace, applies safe defaults for missing subjects, and generates a deterministic `idempotencyKey` (`cleanEmail::subject`).
2. **CRM VIP Lookup & AI Ticket Triage (`Salesforce SOQL` + `Google Gemini`)**
   * Executes a live Salesforce SOQL query (`SELECT Id, Name, Email, Account.Id, Account.Name, Account.Rating FROM Contact WHERE Email = ...`) with `Always Output Data` enabled so both known CRM contacts and net-new web submitters flow smoothly.
   * **Google Gemini** classifies `Category`, `Priority`, and `Sentiment` into strict JSON and drafts a 3–4 sentence empathetic support reply.
   * A defensive JavaScript parser (`try / catch`) strips markdown fences, enforces safe fallback values on malformed outputs, and automatically upgrades `Normal`/`Low` tickets from `Hot` accounts to `High` priority (`Is_VIP = true`).
3. **Idempotent Airtable Audit Log & Salesforce Case Sync**
   * Upserts the master ticket record into **Airtable (`Support_Tickets`)** using `Idempotency_Key` to prevent duplicate ticket rows on webhook retries.
   * Creates a **Salesforce `Case`** guarded by a unique External ID (`Idempotency_Key__c`), linking `ContactId` for recognized VIPs (`Marcus Vance`) or populating `SuppliedName` / `SuppliedEmail` for external submitters (`Elena Rostova`, `Devon Brooks`), and writes the generated `500...` Case ID back to Airtable.
4. **VIP/Critical Slack Escalation & Global Error Net**
   * Conditional `IF` routing sends rich real-time alert cards to **`#support-escalations`** exclusively for `Critical`, `High`, or `Is_VIP = true` tickets—preventing team alert fatigue on routine feature requests.
   * A dedicated **`Error Trigger`** branch logs any runtime node failures to **`Airtable (Error_Logs)`** for full observability.

---

## Proof of Execution & Screenshots

### 1. Airtable Master Support Log (`Support_Tickets`)
Tracks all inbound tickets with AI classifications, VIP flags (`Is_VIP`), drafted responses, status (`Auto-Drafted` vs. `Escalated`), and synced Salesforce Case IDs.

![Airtable Master Support Log](screenshots/02-airtable-support-tickets-master-log.png)

### 2. Salesforce VIP Case Detail & Custom `AI Draft Response`
Demonstrates automated CRM contact association (`Marcus Vance` / `Enterprise Client Corp`), `Escalated` status assignment, External ID deduplication (`Idempotency_Key__c`), and custom field population (`AI_Draft_Response__c`).

![Salesforce VIP Case Detail](screenshots/03-salesforce-vip-case-detail-ai-draft.png)

### 3. Salesforce Open Cases Queue (VIP Contact + Web Submitters)
Shows recognized CRM contacts (`Contact Name`) alongside net-new inbound web tickets (`Web Name`) inside the active support queue.

![Salesforce Open Cases Queue](screenshots/04-salesforce-support-cases-queue.png)

### 4. Real-Time Slack Escalation Alerts (`#support-escalations`)
Only high-severity and VIP tickets trigger immediate Slack alerts containing the customer's VIP tier, suggested AI reply, and direct Salesforce Case ID.

![Slack VIP Support Escalations](screenshots/05-slack-vip-support-escalation-alerts.png)

### 5. Global Error Audit Table (`Error_Logs`)
Captures workflow name, failing node, error message, and timestamp whenever an execution exception occurs.

![Airtable Workflow Error Logs](screenshots/06-airtable-workflow-error-logs.png)

---

## Tech Stack
* **Orchestration:** n8n (`Webhook`, `Code` JS, `IF`, `No Operation`, `Error Trigger`)
* **AI Model:** Google Gemini (`models/gemini-2.5-flash-lite`) via LangChain `Basic LLM Chain`
* **CRM:** Salesforce Developer Edition (`Contact` SOQL lookup, `Case` creation with custom `AI_Draft_Response__c` & `Idempotency_Key__c` External ID)
* **Operational Database & Audit Layer:** Airtable (`Support_Tickets` & `Error_Logs`)
* **Team Alerting:** Slack (`#support-escalations`)

---

## Repository Structure

```text
├── n8n_Blueprint_AI_Support_Triage.json   # Importable n8n workflow blueprint (credentials stripped)
├── screenshots/
│   ├── 01-n8n-ai-support-ticket-triage-architecture.png
│   ├── 02-airtable-support-tickets-master-log.png
│   ├── 03-salesforce-vip-case-detail-ai-draft.png
│   ├── 04-salesforce-support-cases-queue.png
│   ├── 05-slack-vip-support-escalation-alerts.png
│   └── 06-airtable-workflow-error-logs.png
├── LICENSE
└── README.md
```

---

## Quick Setup & Testing

1. **Import Blueprint:** Download `n8n_Blueprint_AI_Support_Triage.json` and import it into your n8n instance (`Workflows → Import from File`).
2. **Configure Credentials:** Connect your **Salesforce OAuth2**, **Google Gemini API**, **Airtable Personal Access Token**, and **Slack OAuth2** credentials.
3. **Provision Custom Salesforce Case Fields:**
   * `AI_Draft_Response__c` (`Text Area (Long)`)
   * `Idempotency_Key__c` (`Text(255)`, `Unique`, `External ID`)
4. **Test via `curl`:**
   ```bash
   curl -X POST "YOUR_N8N_WEBHOOK_URL" \
     -H "Content-Type: application/json" \
     -d '{
       "customer_name": "Marcus Vance",
       "customer_email": "marcus@enterpriseclient.com",
       "subject": "Checkout API returning 500 error in production",
       "message": "Our live checkout has been failing for 20 minutes. We need an engineer looking at this immediately."
     }'
   ```

## License
Distributed under the [MIT License](LICENSE).
