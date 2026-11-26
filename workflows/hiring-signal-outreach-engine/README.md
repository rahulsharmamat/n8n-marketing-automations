# Hiring-signal outreach engine

**A B2B prospecting pipeline that turns live job ads into personalised first emails. It finds the vacancy, finds the right person, writes to them about that exact role, and sends a daily Excel report. Caps, a suppression list and a dry-run mode are built in.**

A company that is hiring right now has a live, specific problem. This workflow reads job boards and ATS career pages every day, picks employers who fit, finds a real HR or founder contact, and has an LLM write an email that refers to *their* ad: the role, the city and the requirements in their own words. It does not send a generic pitch.

I built it for the outbound motion at [Hireonix AI](https://hireonixai.com). This public version is generalised: the product facts, prompts, pricing, links, keys and data are all stripped out and replaced with placeholders you fill in.

## Architecture

```mermaid
flowchart TD
    A[Market Input<br/>called once per market<br/>by a parent workflow] --> B[(Data Tables<br/>past leads + suppression list)]
    B --> C[Fetch Vacancies<br/>Jooble · JSearch · MyCareersFuture]
    C --> D[Build ATS Query] --> E[ATS Search<br/>Linkup → Tavily] --> F[Fetch ATS Boards<br/>Greenhouse · Lever · Ashby]
    F --> G[Pick New Leads<br/>dedupe · fit filter · daily pool]
    G --> H{Email in the ad?}
    H -->|no| I[Web Search + Find Email Online<br/>site crawl · Clearbit fallback]
    I --> J{Still no email?}
    J -->|yes| K[Apollo<br/>find HR contact → reveal email]
    H -->|yes| L[Collect Leads]
    J -->|no| L
    K --> L
    L --> M[Find Phone Number] --> N[Apply Caps<br/>ramp-up · priority · suppression]
    N --> O[Gemini draft<br/>structured JSON]
    O -->|error| P[Groq fallback draft]
    O --> Q[Parse Draft<br/>validate · template fallback]
    P --> Q
    Q --> R{Live run?}
    R -->|yes| S[(Save to lead list)] --> T[Outlook send]
    R -->|dry run| U[Build Report]
    T --> U
    U --> V[Excel of all leads] --> W[Outlook: daily report]
```

## How it works

| Stage | What happens |
|-------|--------------|
| 1. Sourcing | Pulls fresh vacancies from Jooble (one key per country site), JSearch / Google for Jobs and Singapore's public MyCareersFuture API. Keywords and cities rotate daily so each run covers new ground. |
| 2. ATS discovery | Builds site searches for Greenhouse, Lever and Ashby career pages, reads company slugs, then pulls each company's public job board, which needs no key. |
| 3. Selection | Drops leads that were already seen, that are on the suppression list, that come from free-mail or blocked domains, or that are a poor fit (frontline shift roles, single-outlet shops, wrong-country results). |
| 4. Contact discovery | Uses the email in the ad first. If there isn't one, it runs a web search and crawls the company site's homepage and up to 4 contact or career pages, with Clearbit name lookup as a free fallback. Only if that fails does it call Apollo, and then it only accepts a **verified** email on the employer's own domain. |
| 5. Phone lookup | Finds a switchboard or HR number from the ad or the website for the sales team's manual follow-up. |
| 6. Caps and priority | Ranks leads: a named person in the ad, then a verified Apollo person, then a named person on the website, then generic inboxes. Applies the daily cap. |
| 7. Drafting | Gemini writes the email as strict JSON (`language, segment, subject, body`). It replies in the ad's language, classifies the employer into a segment and follows a fixed structure: context, the role's hiring problem, six concrete steps, cost, offer. If Gemini errors, Groq takes over. If both fail, a deterministic template is used, so a lead with a valid email is never dropped. |
| 8. Send and log | On a live run, every lead is saved to a Data Table, then sent from Outlook, with optional CC. |
| 9. Reporting | A daily email lists what was sent and what needs manual follow-up, with an Excel file of every lead in that market attached. |

## Guardrails

| Risk | How the workflow handles it |
|------|-----------------------------|
| Burning a new sending domain | Daily cap ramps up: 10 emails a day in week 1, 20 in week 2, then 40 (counted from `start_date`) |
| Emailing someone twice | Vacancy IDs and contacted emails are checked against the lead list before anything is picked |
| Ignoring opt-outs | Every run loads the suppression list first; suppressed emails *and* their domains are skipped |
| Emailing the wrong company | An Apollo contact is used only if the company name matches the email domain |
| Placeholder addresses | `first@`, `firstname.lastname@` and similar template emails are never sent |
| Hallucinated claims | The system prompt allows only the facts and approved claims you list, and forbids invented customers, results or competitor prices |
| Broken AI output | The parser looks for valid JSON anywhere in the response, and rejects drafts that lost the exact contact line or signature |
| Rate limits | Groq fallback runs one item every 30 seconds, and leads that missed a draft are re-queued for up to 14 days |
| Code node time limit | Web lookups run 8 at a time inside a 45 to 48 second budget, because n8n stops a Code step at 60 seconds |
| Testing on real people | `dry_run: true` caps the run at 3 leads, saves nothing, sends nothing and marks the report `[TEST]` |

Every email ends with a one-line opt-out ("Wrong person or wrong time? Just reply briefly and I won't contact you again."). Before going live, check the cold-email rules where you send: CAN-SPAM in the US, CASL in Canada, PDPA in Singapore, and India's DPDP Act. Add your postal address or an unsubscribe link if your market requires one.

## Setup

1. Import [`workflow.json`](workflow.json) (**Workflows → Import from file**).
2. Add credentials:
   - **Apollo**: a Header Auth credential with `x-api-key: <your key>`, used by both Apollo nodes
   - **Google Gemini** for **Draft Email**, and **Groq** for **Groq Model**
   - **Microsoft Outlook** (OAuth2) for the four send nodes, using the mailbox you send from
3. Add API keys. Put your Jooble keys (one per country site) and RapidAPI JSearch key in **Fetch Vacancies**, and your Linkup and Tavily keys in **Web Search** and **ATS Search**. Any `YOUR_…` key left in place is skipped. For anything beyond a test, move these into n8n credentials or environment variables.
4. Create two Data Tables, `lead_list` and `suppression_list`, and put their IDs in place of `YOUR_LEAD_LIST_TABLE_ID` and `YOUR_SUPPRESSION_TABLE_ID`.
5. Open **Draft Email** and fill in the three `<<EDIT ME>>` blocks in the system prompt: what your product does, your plans, and the claims you're approved to make.
6. Call this workflow from a parent workflow, with a Schedule Trigger → Execute Workflow node per market, passing a config like [`market-input.example.json`](market-input.example.json).
7. Run once with `dry_run: true`, read the report, then switch it to `false`.

## Market input fields

| Field | Purpose |
|-------|---------|
| `market`, `market_label`, `timezone` | Which market this run covers, plus the report's label and clock |
| `start_date` | Starts the ramp-up schedule for the daily cap |
| `dry_run` | `true` means a test run: nothing saved, nothing sent |
| `keywords`, `keywords_per_run`, `jooble_locations`, `locations_per_run`, `jsearch`, `mcf` | What to search, and how much to rotate per run |
| `allow_apollo` | Turns Apollo enrichment off in markets where you don't want it |
| `price_by_country` | The paid-plan price the email quotes, by ISO country code, with `*` as the default |
| `product_name`, `company_url`, `signup_url`, `meeting_url`, `video_url`, `enterprise_video_url`, `contact_email`, `sender_name`, `sender_title` | Links, contact line and signature used in every email |
| `template_points`, `template_cost_line` | Body of the fallback template if both LLMs fail |
| `email_cc`, `report_to`, `report_cc` | Where copies and the daily report go |

## Stack

n8n · JavaScript Code nodes · Jooble API · JSearch (RapidAPI) · Greenhouse, Lever and Ashby public job boards · Linkup and Tavily search · Clearbit autocomplete · Apollo.io · Google Gemini · Groq · Microsoft Outlook · n8n Data Tables · built with Claude via the n8n MCP server
