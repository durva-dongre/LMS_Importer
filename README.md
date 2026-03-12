# LMS Migration Pipeline

A Google Colab-based data pipeline that consolidates content from multiple Google Sheets into a master sheet and syncs it with Frappe LMS — with built-in validation, enrichment, and data analysis.

**Authors:** [@omsandippatil](https://github.com/omsandippatil) · [@durva-dongre](https://github.com/durva-dongre) · **Manager:** [@nithun](https://github.com/nithun)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ajzzylIWh5lci4T7QYXzcGlIb5MoeTyb#scrollTo=NPAGPDya6EGB)

---

## Overview

The pipeline runs as five sequential Colab scripts. Each script builds on the output of the previous one — run them in order.

---

## Scripts

**Script 1 — Index Builder**
Scans all batch sheets and extracts row-level links into a unified index. Deduplicates entries and tracks sync state across batches.

**Script 2 — Data Extractor**
Pulls full content rows from each batch sheet using the index built in Script 1. Writes everything into the master sheet, flagging new vs. modified vs. unchanged rows.

**Script 3 — Data Validator & Inreview Manager**
Validates each row against required field rules. Rows that pass go into the main queue; rows with partial data (e.g. insufficient quiz questions) are moved to an `Inreview` tab for manual review. Invalid rows are skipped entirely.

**Script 4 — Duration Filler, Content Enricher & Row Analyser**
Uses the Groq API to fill missing duration fields, enrich thin content, and run per-row analysis. Requires a `GROQ_API_KEY` Colab param.

**Script 5 — Data Migration**
Authenticates with Frappe LMS and pushes validated rows from both the `main` and `Inreview` sheets. Writes back Frappe record IDs (`ID_Vertical`, `ID_Course_Level`, etc.) into the master sheet on success. Requires `FRAPPE_URL`, `API_KEY`, and `API_SECRET` Colab params.

**Data Analysis** *(Optional)*
Standalone analysis notebook for reporting on pipeline output — row counts, failure rates, vertical distributions, and content coverage.

---

## How to Use

1. Click **Open in Colab** above and authenticate your Google account when prompted.
2. Fill in the form params at the top of each script that requires them:
   - Script 4: `GROQ_API_KEY`
   - Script 5: `FRAPPE_URL`, `API_KEY`, `API_SECRET`
3. Run scripts **1 → 5 in sequence**. Do not skip steps.
4. After Script 5 completes, check the master sheet — synced rows will have their Frappe IDs populated and a `Synced_At` timestamp.
5. Rows in the `Inreview` tab can be corrected manually and re-synced by re-running Script 5.

---

## Requirements

- Google account with access to the source batch sheets and master sheet
- Frappe LMS instance with API credentials
- Groq API key (for Script 4)
- Colab runtime (free tier works for Scripts 1–3; Scripts 4–5 may benefit from a paid runtime for longer timeouts)

---

## Notes

- The pipeline is idempotent — re-running any script won't duplicate data, it will only process new or changed rows.
- All Colab secrets are entered as form params directly in the notebook UI — no `.env` files or manual editing needed.
- Failed rows are logged at the end of each script run with the reason for failure.
