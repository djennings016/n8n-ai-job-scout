# AI Job Scout (n8n Multi-ATS Scraper + Rubric Scorer)

An automated **n8n** job-hunting pipeline that monitors multiple ATS platforms directly — **Ashby**, **Workday**, **Recruitee**, and **Taleo RSS** — deduplicates against a Google Sheet, extracts structured job descriptions via **OpenRouter**, scores every posting against your CV using a strict evidence-based rubric, alerts you on **Discord**, and saves Markdown handoff files for rapid application drafting.

---

## Why This Exists

Most automated job scrapers either pay for brittle LinkedIn proxies or ask an LLM *"rate this job 1–10"* (which produces inflated, hallucinated 85/100 scores).

This workflow solves both:
- **Direct ATS ingestion (zero paid scrapers):** Pulls directly from public ATS endpoints — Ashby JSON API, Workday `siteMap.xml` + JSON-LD, Recruitee `/api/offers`, and Taleo RSS feeds.
- **Two-stage LLM evaluation:**
  1. **Structured Extraction** pulls verbatim required/preferred skills, seniority, location, work arrangement, and disqualifiers (e.g., mandatory non-English language or non-digital roles).
  2. **Strict Rubric Scoring** forces the model to rate every requirement `MET` / `PARTIAL` / `NOT_MET`, compute years of experience from actual role dates (not self-claimed summaries), and apply deterministic score caps (`74` for one missing must-have, `64` for two+).
- **Cost-aware filtering:** Disqualified roles get logged with score `0` and skip the scoring LLM call completely.
- **Two-tier alerting:**
  - **Unicorns (`90+`)** bypass geography filters and trigger a dedicated 🦄 Discord alert + handoff file.
  - **High Matches (`70–89`)** pass through a local-city/remote gate before triggering a 🎯 Discord alert + handoff file.

---

## Architecture

```mermaid
flowchart LR
    T["Schedule Trigger<br/>(Every 4 Hours)"] --> ATS["Multi-ATS Fetch<br/>Ashby · Workday<br/>Recruitee · Taleo"]
    ATS --> CV["Load Master CV<br/>(/files/career/cv_data.md)"]
    CV --> F["Filter Titles, Locations<br/>& Deduplicate via Google Sheets"]
    F --> EX["Stage 1: Extract JD<br/>(OpenRouter LLM)"]
    EX --> GATE{"Disqualified?<br/>(Language / Non-Digital)"}
    GATE -->|No| SC["Stage 2: Rubric Score 0–100<br/>(OpenRouter LLM)"]
    GATE -->|Yes| LOG
    SC --> LOG["Append Row to Google Sheets"]
    LOG --> U{"Score >= 90?<br/>(Unicorn)"}
    U -->|Yes| DU["🦄 Discord Unicorn Alert<br/>+ Save Handoff .md"]
    U -->|No| GEO{"Score >= 70 AND<br/>Local or Remote?"}
    GEO -->|Yes| DH["🎯 Discord High Match Alert<br/>+ Save Handoff .md"]
    GEO -->|No| SKIP["Skip Alert<br/>(Logged in Sheet)"]
```

---

## Quick Start

### 1. Prerequisites
- **n8n** (self-hosted via Docker or local) with Node built-ins enabled for reading your CV and writing handoff files:
  ```bash
  NODE_FUNCTION_ALLOW_BUILTIN=fs,path
  ```
- An **OpenRouter** API key (configured as an n8n **Header Auth** credential: `Authorization: Bearer <YOUR_KEY>`).
- A **Google Sheets** OAuth2 credential in n8n.
- A **Discord** channel webhook URL.

### 2. Prepare Your Google Sheet
Create a Google Sheet with three tabs:
1. **`Sheet1`** — Import [`examples/google-sheet-template.csv`](examples/google-sheet-template.csv) for the header row (`Job Title`, `Link`, `Description`, `Date`, `Job Board`, `Candidate Score`, `Extracted Score`, `Status`).
2. **`Archive jobs`** — Same columns as `Sheet1` (move reviewed/old rows here so they are never re-scraped).
3. **`Errors`** — Headers: `Date`, `Node`, `Error`.

### 3. Prepare Your Master CV
Mount a folder to `/files/career` inside n8n and place:
- `cv_data.md` (see [`examples/cv_data.example.md`](examples/cv_data.example.md))
- `generation_rules.md` (see [`examples/generation_rules.example.md`](examples/generation_rules.example.md))

> The `Load Sources` node automatically strips verbose bullet lines (`* `) and optional private sections (`## 4.`, `## 5.`, `## 9.`–`## 12.`) to create a compact, token-efficient scoring CV.

### 4. Import the Workflow
1. Open n8n → **Workflows** → **Import from File** and select [`workflow/ai-job-scout.json`](workflow/ai-job-scout.json).
2. Connect your credentials on:
   - **Google Sheets** nodes (`Get Existing Links`, `Get Sheet1 Links`, `Add to Sheet`, `Log Error`) and replace `YOUR_GOOGLE_SHEET_ID` with your actual Sheet ID.
   - **OpenRouter** HTTP nodes (`Extract JD`, `Score Match`) using Header Auth (`Authorization: Bearer sk-or-...`).
   - **Discord** nodes (`Discord Unicorn Alert`, `Discord High Match Alert`) with your Discord Webhook credential.

---

## What to Customize

| What | Where in the Workflow |
| :--- | :--- |
| **Target companies (Ashby)** | Duplicate **Ashby Example** and change the company slug in `https://api.ashbyhq.com/posting-api/job-board/<slug>?includeCompensation=true`, then read it in **Parse Search Results**. |
| **Target companies (Workday / Recruitee / Taleo)** | Duplicate **Workday Example**, **Recruitee Example**, or **Taleo RSS Example**, update the career site URL, and add the node name to `codeSources` in **Parse Search Results**. |
| **Target job titles & locations** | Update `targetTitles` and `targetLocations` regexes in **Parse Search Results** (and inside the Workday/Recruitee/Taleo nodes). |
| **Scoring rubric & salary floor** | Edit the system prompt in **Score Match** (`CANDIDATE TARGETS` and `COMPENSATION & SENIORITY POLICY`). |
| **Local area filter** | Edit the city regex in **In Area or Remote?** (remote roles pass automatically). |
| **Alert thresholds** | Change `90` in **Unicorn?** or `70` in **In Area or Remote?** / **High Match?**. |
| **LLM model** | Swap `deepseek/deepseek-v4-flash` in **Extract JD** and **Score Match** for any OpenRouter model. |

---

## Handoff Artifacts

Every Unicorn (`90+`) and High Match (`70+` local/remote) automatically writes a structured Markdown file to `/files/applications/handoff/YYYY-MM-DD-s<score>-<company>-<title>.md` containing:
- Job link, board, and numeric score
- Full rubric rationale & requirement-by-requirement evidence
- Extracted structured JD JSON
- Raw posting text

You can feed these handoff files directly into Claude, Gemini, or your preferred AI assistant to draft tailored resumes and cover letters grounded in your master CV.

---

## License

[MIT](LICENSE)
