# Part A — Notion Database Schema: `LoF Guest Pipeline`

Built in Notion under `Life of Flow Podcast → Guests`.
Data source: `collection://48c2a8f9-ed7c-47de-ae7a-745c0a846d4b`.

## Properties

### Identity & sourcing
| Property | Type | Notes |
|---|---|---|
| `Name` | Title | |
| `One-liner` | Text | specialty / why notable, ≤140 chars |
| `Source` | Select | X, LinkedIn, Substack, YouTube, Podcast, Conference, Referral, Other |
| `Source URL` | URL | |
| `Fit Domain` | Multi-select | Vascular, Endovascular, MedTech, MedEd, Entrepreneurship, Adjacent, Off-topic |

### Social accounts (one URL + one count each)
| Property | Type |
|---|---|
| `X Handle` / `X Followers` | URL / Number |
| `LinkedIn URL` / `LinkedIn Followers` | URL / Number |
| `Substack URL` / `Substack Subs` | URL / Number |
| `YouTube URL` / `YouTube Subs` | URL / Number |
| `Other Social` / `Other Followers` | URL / Number |
| `Total Reach` | Formula = `X Followers + LinkedIn Followers + Substack Subs + YouTube Subs + Other Followers` |

### Top-3 content signal
| Property | Type | Notes |
|---|---|---|
| `Top Posts` | Text | 3 entries, each: `Platform \| Topic \| URL \| Views \| Comments` |
| `Engagement Note` | Text | typical likes/comments per post, cadence, viral hits |

### Scoring & status
| Property | Type | Notes |
|---|---|---|
| `Fit Score` | Number 1–5 | rubric in README |
| `Engagement Score` | Number 1–5 | rubric in README |
| `Reach Tier` | Select | Micro <10k, Mid 10-100k, Macro 100k-1M, Mega 1M+ |
| `Ladder Step` | Select | Below current, At current, One rung up, Two+ rungs up |
| `Warm Path` | Text | mutual connection / intro route — critical for laddering; blank = cold |
| `Composite Score` | Number | Opus writes during ranking; do not hand-compute |
| `Status` | Select | Prospect, Researching, Shortlisted, Invited, Booked, Recorded, Declined, Hold |

### Provenance
| Property | Type | Notes |
|---|---|---|
| `Date Added` | Date | |
| `Last Enriched` | Date | |
| `Stat Confidence` | Select | High (pulled today/named source), Medium (recent estimate), Low (stale/unverified) |
| `Notes` | Text | |

## Recreate via MCP (SQL DDL)

```sql
CREATE TABLE (
  "Name" TITLE,
  "One-liner" RICH_TEXT,
  "Source" SELECT('X','LinkedIn','Substack','YouTube','Podcast','Conference','Referral','Other'),
  "Source URL" URL,
  "Fit Domain" MULTI_SELECT('Vascular','Endovascular','MedTech','MedEd','Entrepreneurship','Adjacent','Off-topic'),
  "X Handle" URL, "X Followers" NUMBER,
  "LinkedIn URL" URL, "LinkedIn Followers" NUMBER,
  "Substack URL" URL, "Substack Subs" NUMBER,
  "YouTube URL" URL, "YouTube Subs" NUMBER,
  "Other Social" URL, "Other Followers" NUMBER,
  "Total Reach" FORMULA('prop("X Followers") + prop("LinkedIn Followers") + prop("Substack Subs") + prop("YouTube Subs") + prop("Other Followers")'),
  "Top Posts" RICH_TEXT,
  "Engagement Note" RICH_TEXT,
  "Fit Score" NUMBER,
  "Engagement Score" NUMBER,
  "Reach Tier" SELECT('Micro <10k','Mid 10-100k','Macro 100k-1M','Mega 1M+'),
  "Ladder Step" SELECT('Below current','At current','One rung up','Two+ rungs up'),
  "Warm Path" RICH_TEXT,
  "Composite Score" NUMBER,
  "Status" SELECT('Prospect','Researching','Shortlisted','Invited','Booked','Recorded','Declined','Hold'),
  "Date Added" DATE,
  "Last Enriched" DATE,
  "Stat Confidence" SELECT('High','Medium','Low'),
  "Notes" RICH_TEXT
)
```
