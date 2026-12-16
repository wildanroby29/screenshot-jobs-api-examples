<!--
  README ini untuk repo contoh kode publik (mis. rapidapi-examples).
  Struktur repo yang disarankan:

  rapidapi-examples/
  ├── README.md                  <- file ini
  ├── screenshot/
  │   ├── screenshot.js          <- contoh di bawah (JavaScript)
  │   └── extract.py             <- contoh di bawah (Python)
  ├── jobs/
  │   ├── remote-engineers.js
  │   └── changes.py
  └── .env.example               <- RAPIDAPI_KEY=your_key_here

  Catatan: periksa X-RapidAPI-Host di dashboard RapidAPI sebelum publish repo.
  Jangan pernah commit kunci asli; .env masuk .gitignore.
-->

# RapidAPI Examples: Website Screenshots + Career Board Jobs

Small, runnable examples for two APIs published on RapidAPI:

| API | What it does | Free tier | Paid from |
|-----|--------------|-----------|-----------|
| [Website Screenshot, PDF & Text Extraction API](https://rapidapi.com/misterwil29/api/website-screenshot-pdf-text-extraction-api) | Capture any public website as PNG/JPEG/WebP/PDF, or extract clean text & markdown | 100 req/month | $4.99 / 5,000 req |
| [Company Career Board Jobs API](https://rapidapi.com/misterwil29/api/company-career-board-jobs-api-direct-from-employer-sites) | 23,000+ live job postings from 200 company career boards, direct apply links, new/closed change feed | 200 req/month | $14.99 / 10,000 req |

[![RapidAPI](https://img.shields.io/badge/RapidAPI-Screenshot%20API-blue)](https://rapidapi.com/misterwil29/api/website-screenshot-pdf-text-extraction-api)
[![RapidAPI](https://img.shields.io/badge/RapidAPI-Jobs%20API-green)](https://rapidapi.com/misterwil29/api/company-career-board-jobs-api-direct-from-employer-sites)

## Setup

1. Subscribe to the free Basic plan of either API on RapidAPI (links above).
2. Copy your `X-RapidAPI-Key` from the RapidAPI dashboard.
3. Put it in your environment — never commit it:

```bash
export RAPIDAPI_KEY="your_key_here"
```

## Screenshot example (JavaScript, Node 18+)

```js
import { writeFile } from "node:fs/promises";

const params = new URLSearchParams({
  url: "https://www.wikipedia.org",
  device: "mobile",   // desktop | mobile | tablet
  format: "jpeg",     // png | jpeg | webp | pdf
});

const res = await fetch(
  `https://website-screenshot-pdf-text-extraction-api.p.rapidapi.com/api/screenshot?${params}`,
  {
    headers: {
      "X-RapidAPI-Key": process.env.RAPIDAPI_KEY,
      "X-RapidAPI-Host":
        "website-screenshot-pdf-text-extraction-api.p.rapidapi.com",
    },
  }
);

if (!res.ok) throw new Error(`Screenshot failed: ${res.status}`);
await writeFile("wikipedia-mobile.jpg", Buffer.from(await res.arrayBuffer()));
```

Useful options: `full_page=true`, `dark_mode=true`, `preset=og_image`
(1200×630 social card), custom `width`/`height`, `scale` up to 3.
Ad blocking and cookie-banner hiding are on by default. Typical
response time is 1–4 seconds; identical requests are cached for
10 minutes.

## Text extraction example (Python)

```python
import os
import requests

resp = requests.get(
    "https://website-screenshot-pdf-text-extraction-api.p.rapidapi.com/api/extract",
    params={"url": "https://example.com/"},
    headers={
        "X-RapidAPI-Key": os.environ["RAPIDAPI_KEY"],
        "X-RapidAPI-Host": "website-screenshot-pdf-text-extraction-api.p.rapidapi.com",
    },
    timeout=60,
)
resp.raise_for_status()
data = resp.json()
print(data["title"], "-", data["markdown"][:200])
```

Returns `title`, `description`, `image` (Open Graph), `text`,
`markdown` and `links` — ready for LLM/RAG pipelines.

## Jobs example: remote engineers (JavaScript)

```js
const params = new URLSearchParams({
  q: "engineer",
  remote: "true",
  limit: "25",        // max 50 per request
});

const res = await fetch(
  `https://company-career-board-jobs-api-direct-from-employer-sites.p.rapidapi.com/api/jobs?${params}`,
  {
    headers: {
      "X-RapidAPI-Key": process.env.RAPIDAPI_KEY,
      "X-RapidAPI-Host":
        "company-career-board-jobs-api-direct-from-employer-sites.p.rapidapi.com",
    },
  }
);

const data = await res.json();
for (const job of data.results) {
  console.log(`${job.title} @ ${job.company} — ${job.apply_url}`);
}
```

Postings come directly from employer career boards via the official
public APIs of Greenhouse, Lever, Ashby, SmartRecruiters and Workable —
no aggregator duplicates, apply links go straight to the employer,
re-synced every 6 hours. Salary appears only when the employer states
it. Filters: keyword, company, location, country, remote, employment
type, department, seniority, has-salary, posted date range.

## Jobs example: what opened/closed since yesterday (Python)

```python
import os
from datetime import datetime, timedelta, timezone

import requests

since = (datetime.now(timezone.utc) - timedelta(days=1)).isoformat()
resp = requests.get(
    "https://company-career-board-jobs-api-direct-from-employer-sites.p.rapidapi.com/api/jobs/changes",
    params={"since": since},
    headers={
        "X-RapidAPI-Key": os.environ["RAPIDAPI_KEY"],
        "X-RapidAPI-Host": "company-career-board-jobs-api-direct-from-employer-sites.p.rapidapi.com",
    },
    timeout=60,
)
resp.raise_for_status()
changes = resp.json()
print("new:", changes["new_jobs"]["total_results"],
      "closed:", changes["closed_jobs"]["total_results"])
```

Also available: `/api/jobs/companies` (every tracked company with its
live job count) and `/api/jobs/stats` (coverage and freshness), so you
can verify coverage before paying.

## Pricing

**Screenshot:** Basic $0/100 · Pro $4.99/5,000 · Ultra $14.99/20,000 ·
Mega $39.99/60,000 requests/month.

**Jobs:** Basic $0/200 · Pro $14.99/10,000 · Ultra $39.99/50,000 ·
Mega $79.99/200,000 requests/month, up to 50 postings per request.

## Honest limits

Screenshot: no IP-country/proxy choice or stealth anti-bot layer, no
S3/webhook/video, modest rendering capacity — best for apps and side
projects. Jobs: 200 curated company boards, not the whole internet; no
company logos; keyword-based skill/seniority extraction; 6-hour sync,
not real time.

Questions or a company you want tracked? Leave a comment on the
RapidAPI listing.
