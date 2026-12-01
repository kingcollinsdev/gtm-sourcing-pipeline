# GTM Sourcing & Enrichment Pipeline

A self-initiated data pipeline built to demonstrate GTM engineering: sourcing at scale, data cleaning, signal-based scoring, LLM-assisted outreach, and CRM orchestration.

## The Problem
B2B enterprise software teams selling to German Mittelstand companies need a repeatable way to identify accounts with complex organizational structures (multi-entity, PE-backed), detect active buying triggers (ERP migrations, acquisitions), and reach decision-makers with relevant, personalized messages.

This project builds a working prototype of that outbound GTM engine.

## The Pipeline
1. **Source:** Collect verified companies from public sources.
2. **Enrich:** Add `pe_backed`, `acquisition`, `erp_hiring`, and `multi_entity` signals based on public evidence.
3. **Clean:** Normalize company names, flag ICP-fit issues, and quarantine unverified rows to prevent scoring bad data.
4. **Score:** Rank companies using a transparent, signal-based ICP weighting model.
5. **Draft:** Generate AI-assisted outreach drafts for top-ranked accounts.
6. **Orchestrate:** Sync clean records to HubSpot and track pipeline health in Looker Studio.

## ICP Definition
**Target:** Multi-entity German Mittelstand companies (50–500 employees).

**Signals (in priority order):**
1. **PE-backed (Fit)** — Private equity ownership drives consolidated reporting and operational rigor.
2. **Recent acquisition (Timing)** — Integrating a new entity creates immediate system and reporting pain.
3. **Hiring ERP roles (Timing)** — Active finance or infrastructure migrations indicate systems are in flux.
4. **Multi-entity (Fit)** — Structural complexity across multiple subsidiaries.

**Philosophy:** Fit over timing. A company with the right structure has the core operational need; timing signals decide when to reach out.

## Results & Data Quality
*Full audit logs are documented in `data_quality_report.md`.*
* **Sourced:** 45 German Mittelstand companies across 7 public sources.
* **Quarantined:** 18 rows (flagged `verify_*`) due to unverified ownership or ICP-fit data—quarantined rather than deleted to preserve an audit trail.
* **Excluded:** 1 row (an existing customer) marked `excluded_customer`.
* **Scored:** 26 fully verified accounts.

### The Scoring Finding (Why 22 Companies Tied)
* **Weights:** PE-backed (+3), Recent Acquisition (+2), ERP Hiring (+2), Multi-entity (+1). Max score: 8.
* **Finding:** 22 of the 26 verified companies scored exactly 3. Because PE-backing carries the highest weight and most verified accounts lacked secondary timing signals, they clustered into a 22-way tie.
* **Why this matters:** Forcing a 1-to-26 ranking would have produced an arbitrary Top 10 driven by noise. Documenting the tie honestly prevents BDRs from chasing false priority signals.

### LLM Outreach & Hallucination Findings
Programmatic prompts were generated for 10 target accounts using the OpenAI API to draft personalized first-touch emails.
* **Finding:** 5 out of 10 drafts contained at least one factual hallucination (wrong PE owner, invented acquisition target, or incorrect date).
* **Fix:** Automated sending was blocked. All drafts were routed to `data/ranked_outreach_drafts.csv` with a mandatory `draft_review` column, enforcing a human-in-the-loop gate before outbound execution.

## HubSpot & Dashboard
* **HubSpot:** All 26 verified accounts were synced with a custom `ICP Score` property and source traceability so BDRs can filter high-fit accounts directly in the CRM.
* **Dashboard:** The Looker Studio dashboard visualizes pipeline health and score distribution, surfacing the 22-way tie transparently.

## Dashboard
![Pipeline Dashboard](docs/dashboard_screenshot.png)

## HubSpot CRM
![HubSpot Import](docs/hubspot_screenshot.png)

## Tech Stack
Python (pandas), SQLite, HubSpot CRM, Looker Studio, OpenAI API.

## How to Run
```bash
python src/01_source.py
python src/02_enrich.py
python src/03_clean.py
python src/04_score.py
python src/05_outreach_draft.py
