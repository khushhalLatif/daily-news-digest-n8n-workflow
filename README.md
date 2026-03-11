# Daily News Digest — Tax & Migration (n8n Workflow)

An automated daily news digest system built in n8n that aggregates content from **10+ sources** — RSS feeds, government portals, and YouTube — filters it using AI, summarizes it, and delivers a styled HTML email every morning at 5AM. Built for a "Plan B" audience: German, Austrian, and Swiss citizens researching taxation, migration, and second residency.

---

## 📸 Screenshots

### Workflow Canvas
![Workflow Canvas](screenshots/workflow-preview.png)

### Email Output
![Email Output](screenshots/email-output-preview.png)

---

## 🔍 What It Does

- Pulls articles from 10+ RSS/HTTP sources every morning at **5:00 AM**
- Scrapes Austrian and Swiss government portals that don't have standard RSS feeds
- Searches YouTube for relevant videos using dynamic keyword lists from Google Sheets
- **Deduplicates** all items by URL to prevent repeats
- **AI filters** content for relevance using OpenAI (only tax, migration, residency topics pass)
- **AI summarizes** each passing article in a consistent format
- Builds a styled **HTML email digest** and sends via Gmail
- **Archives** every digest entry to a Google Sheets log with date, source, summary, and link

---

## 🏗️ Architecture

```
Schedule Trigger (5AM daily)
        │
        ├── RSS Feeds (8 sources)
        │     ├── BMF Germany Tax
        │     ├── BMF Germany News
        │     ├── BMF Public Finance
        │     ├── BMF Intl Finance
        │     ├── Sovereign Man
        │     ├── iAmExpat / Expat Network
        │     ├── IMI Daily
        │     └── Offshore Citizen (HTTP + custom XML parser)
        │
        ├── Government Portals (HTTP scraping)
        │     ├── BMF Austria (HTTP Request + tag)
        │     └── Swiss EFD (HTTP Request + HTML extract)
        │
        └── YouTube
              └── Dynamic keywords from Google Sheets → YouTube Search
                        │
                        ▼
              Merge All Sources (sequential merge nodes)
                        │
                        ▼
              Deduplication (by URL/link)
                        │
                        ▼
              AI Filter (OpenAI via n8n LLM chain)
              — Keeps only tax, migration, residency content
                        │
                        ▼
              AI Summary (OpenAI via n8n LLM chain)
              — Consistent summary format per item
                        │
                        ├── Build HTML Email → Send via Gmail
                        │
                        └── Append to Google Sheets Archive
```

---

## ⚙️ Tech Stack

| Component | Tool |
|---|---|
| Workflow engine | n8n |
| AI filtering & summarization | OpenAI (GPT-4o) via n8n LLM Chain |
| RSS parsing | n8n RSS Feed node + custom HTTP + XML parser |
| Government portal scraping | HTTP Request + HTML Extract nodes |
| YouTube search | YouTube Data API v3 via HTTP Request |
| Keyword management | Google Sheets |
| Email delivery | Gmail node |
| Digest archiving | Google Sheets |

---

## 📦 Sources Covered

| Source | Type | Country Focus |
|---|---|---|
| BMF Germany (Tax) | RSS | 🇩🇪 Germany |
| BMF Germany (News) | RSS | 🇩🇪 Germany |
| BMF Germany (Public Finance) | RSS | 🇩🇪 Germany |
| BMF Germany (Intl Finance) | RSS | 🇩🇪 Germany |
| BMF Austria | HTTP scrape | 🇦🇹 Austria |
| Swiss EFD | HTTP scrape | 🇨🇭 Switzerland |
| Sovereign Man | RSS | 🌍 Global |
| Offshore Citizen | HTTP + XML parser | 🌍 Global |
| iAmExpat / Expat Network | RSS | 🌍 Global |
| IMI Daily | RSS | 🌍 Global |
| YouTube | API (dynamic keywords) | 🌍 Global |

---

## 🧠 Key Technical Challenges Solved

**1. Non-standard RSS sources**
Offshore Citizen's feed required a custom HTTP Request node with spoofed User-Agent headers and a regex-based XML parser in a Code node to handle CDATA sections and malformed tags.

**2. Government portals without RSS**
Austrian BMF and Swiss EFD don't publish RSS feeds. These are scraped via HTTP Request nodes with HTML extraction logic.

**3. Merge node architecture**
With 10+ sources, n8n's Merge node only accepts 2 inputs. Built a sequential accumulator chain (Merge RSS 1-2 → Acc 2 → Acc 3 ... → Acc 8) to combine all sources without data loss.

**4. AI filtering before summarization**
Running summarization on all articles would waste tokens. A filter LLM chain runs first and only passes relevant items downstream, significantly reducing OpenAI costs.

**5. Dynamic YouTube keywords**
YouTube search keywords are managed in a Google Sheets tab — no workflow edits needed to update search terms. Client can update keywords directly in the sheet.

---

## 📧 Email Output

The digest email includes:
- Date header
- Per-item sections with: **title**, **source**, **AI summary**, **read more link**
- Clean HTML styling for readability across email clients

---

## 🗂️ Google Sheets Integration

Two sheets used:
- **Keywords tab** — YouTube search terms (client-managed)
- **Digest Archive tab** — Every digest entry logged with: Date, Timestamp, Source, Summary, Link

---

## 🚀 Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- OpenAI API key
- Google Sheets OAuth credentials
- Gmail OAuth credentials
- YouTube Data API v3 key

### Configuration
1. Import the workflow JSON into n8n
2. Connect credentials: OpenAI, Google Sheets, Gmail, YouTube API
3. Update the Google Sheets document ID to point to your own sheet
4. Set recipient email in the Send Email node
5. Activate workflow — runs automatically at 5AM daily

---

## 📁 Files

```
├── Daily_News_Digest___Tax___Migration.json   # n8n workflow export
└── README.md
```

---

## 💡 Use Cases

This workflow pattern can be adapted for any niche newsletter or daily briefing:
- Legal/regulatory monitoring
- Competitor news tracking
- Industry-specific content digests
- Internal team news briefings

---

*Built with n8n | OpenAI | Google Sheets | Gmail*
