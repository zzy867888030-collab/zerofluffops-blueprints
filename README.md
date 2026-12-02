# Zero-Fluff Ops — Free Make.com & n8n `.json` Blueprints (2026 Cost-Verified)

> **18 ready-to-import automation blueprints (9 Make.com + 9 n8n) paired with real 2026 monthly cost math. Zero email gate. Zero fluff.**

Most template directories hand you raw JSON without telling you what it will actually cost to run at 2,000–10,000 monthly executions—or lock you into a single platform.

Every blueprint in this repo ships in **both Make.com and n8n versions**, engineered with **early deterministic noise filters** and **BYO LLM API keys** so you avoid Zapier per-task traps, Clay seat taxes, and workspace AI credit lockouts.

---

### Interactive Tools & Resources
- **2026 AI Automation Cost Calculator:** [zerofluffops.com](https://zerofluffops.com/) — compare Zapier vs. Make.com vs. n8n Cloud vs. ~$6/mo Self-Hosted n8n in 10 seconds
- **Weekly Cost Math & Blueprints Newsletter:** [zerofluffops.substack.com](https://zerofluffops.substack.com/)
- **48-Hour Zero-Password Migration ($299 Flat):** [zerofluffops.com/migrate.html](https://zerofluffops.com/migrate.html) — rebuild your top 3–5 Zapier/Pipedream/Clay flows with a 24h Parallel-Run zero-dropped-lead guarantee

---

## Blueprint Directory (18 Importable `.json` Files)

| # | Use Case & 2026 Cost Verdict | Make.com Blueprint | n8n Workflow | Full Cost Breakdown |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **AI Inbox Triage + Notion Approval Queue** (Cut per-step AI loop burn) | [make.json](blueprints/make/2026-11-25-issue-001-make.json) | [n8n.json](blueprints/n8n/2026-11-25-issue-001-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-11-25-issue-001.html) |
| **02** | **Pipedream Shutdown Migration: AI Meeting Notes → Notion & CRM** | [make.json](blueprints/make/2026-11-26-issue-002-make.json) | [n8n.json](blueprints/n8n/2026-11-26-issue-002-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-11-26-issue-002.html) |
| **03** | **Zapier High-Volume Audit & Early-Filter Webhook Router** (-70% bill) | [make.json](blueprints/make/2026-11-26-issue-003-make.json) | [n8n.json](blueprints/n8n/2026-11-26-issue-003-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-11-26-issue-003.html) |
| **04** | **Notion AI Credit Cap Workaround (BYO-Key Auto-Summarizer)** | [make.json](blueprints/make/2026-11-27-issue-004-make.json) | [n8n.json](blueprints/n8n/2026-11-27-issue-004-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-11-27-issue-004.html) |
| **05** | **OpenAI Agent Builder Sunset Replacement (Multi-Step Agent)** | [make.json](blueprints/make/2026-11-28-issue-005-make.json) | [n8n.json](blueprints/n8n/2026-11-28-issue-005-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-11-28-issue-005.html) |
| **06** | **Replace Zapier MCP (2x Tax) With Native n8n MCP Server / Make Bridge** | [make.json](blueprints/make/2026-11-29-issue-006-make.json) | [n8n.json](blueprints/n8n/2026-11-29-issue-006-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-11-29-issue-006.html) |
| **07** | **ClickUp AI Super Credits Workaround (Status-Gated BYO-Key Triage)** | [make.json](blueprints/make/2026-11-30-issue-007-make.json) | [n8n.json](blueprints/n8n/2026-11-30-issue-007-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-11-30-issue-007.html) |
| **08** | **Gemini 4 Rate Doubling Defense: 2-Tier LLM Model Router (-79% tokens)** | [make.json](blueprints/make/2026-12-01-issue-008-make.json) | [n8n.json](blueprints/n8n/2026-12-01-issue-008-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-12-01-issue-008.html) |
| **09** | **Clay ($446/mo) Replacement: 3-Layer Lead Enrichment Waterfall (-86%)** | [make.json](blueprints/make/2026-12-02-issue-009-make.json) | [n8n.json](blueprints/n8n/2026-12-02-issue-009-n8n.json) | [Read Guide](https://zerofluffops.com/guides/2026-12-02-issue-009.html) |

---

## How to Import in 60 Seconds

### Make.com (`blueprints/make/*.json`)
1. Open your [Make.com](https://zerofluffops.com/go/make?src=github-blueprints) account and create a **New Scenario**.
2. Click the **`•••` (More)** menu at the bottom toolbar → **Import Blueprint**.
3. Upload the `.json` file, connect your own OAuth/API keys, and run one test bundle.

### n8n (`blueprints/n8n/*.json`)
1. Open your n8n Cloud workspace or [1-Click Self-Hosted n8n VPS (~$6/mo)](https://zerofluffops.com/go/vps?src=github-blueprints).
2. Create a **New Workflow** → click **`•••`** (top right) → **Import from File**.
3. Select the `.json` file, attach your credentials, and toggle **Active**.

> **Self-Hosting Tip:** When running n8n in Docker/VPS, set `EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE=168`, and set `WEBHOOK_URL` explicitly to your `https://` domain so logs never fill your disk and webhooks register cleanly.

---

## License & Disclosure
- All `.json` blueprints in this repository are released under the **MIT License** — use them freely for personal or client projects.
- *Affiliate Disclosure: Some infrastructure links above (such as `/go/make` and `/go/vps`) are affiliate/referral links that help keep our benchmarks and blueprints 100% free.*
