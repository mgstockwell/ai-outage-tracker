# Outage candidates, 2026-12-28

Scan of the last 7 days: 7 matching articles or status entries, grouped into 3 possible incidents.

Likely incidents go on the watch list and are normally stored after their watch period. Qualifying mapped consumer-app incidents are stored immediately. Other mentions and unclassified discovery leads require review.

## Watch list (`data/tracking.csv`)

2 new, 0 updated, 9 stored this week. 39 still being watched.

**Stored in `data/outages.csv` this week** (check them in this PR's diff):
- 2026-12-07 ChatGPT: cause not disclosed, duration 24 h, no report count
- 2026-12-07 Claude: cause not disclosed, duration 0.1 h, no report count
- 2026-12-07 AT&T: cause not disclosed, duration unknown, no report count
- 2026-12-05 Chase: cause Software bug, duration unknown, no report count
- 2026-12-04 ChatGPT: cause not disclosed, duration 1 h, no report count
- 2026-12-04 Instagram: cause not disclosed, duration 3 h, no report count
- 2026-12-03 Microsoft 365: cause not disclosed, duration unknown, no report count
- 2026-12-03 Cloudflare: cause not disclosed, duration 0.2 h, no report count
- 2026-12-03 T-Mobile: cause not disclosed, duration unknown, no report count

**New this week:**
- 2026-12-26 Cloudflare (Cloud & infrastructure), stores on 2027-01-16
- 2026-12-27 Claude (AI services), stores on 2027-01-17

| Incident | Service | Sources | Reports | Duration | Cause | Stores on |
|---|---|---|---|---|---|---|
| 2026-12-23 | Discord | 2 |  |  | ? | 2027-01-13 |
| 2026-12-22 | Microsoft Azure | 3 |  | 18 h | ? | 2027-01-12 |
| 2026-12-22 | X (Twitter) | 5 |  |  | ? | 2027-01-12 |
| 2026-12-22 | Verizon | 5 |  |  | ? | 2027-01-12 |
| 2026-12-21 | WhatsApp | 2 |  |  | ? | 2027-01-11 |
| 2026-12-21 | Cloudflare | 1 |  |  | ? | 2027-01-11 |
| 2026-12-21 | Claude | 1 |  |  | ? | 2027-01-11 |
| 2026-12-21 | T-Mobile | 3 |  |  | ? | 2027-01-11 |
| 2026-12-20 | ChatGPT | 25 |  | 0.2 h | ? | 2027-01-10 |
| 2026-12-20 | Microsoft 365 | 3 |  | 24 h | ? | 2027-01-10 |
| 2026-12-20 | AT&T | 2 |  |  | ? | 2027-01-10 |
| 2026-12-18 | Verizon | 12 |  |  | ? | 2027-01-08 |
| 2026-12-18 | Cloudflare | 6 |  |  | ? | 2027-01-08 |
| 2026-12-18 | Spotify | 2 |  |  | ? | 2027-01-08 |
| 2026-12-18 | Claude | 1 |  |  | ? | 2027-01-08 |
| 2026-12-17 | Grok | 4 |  |  | ? | 2027-01-07 |
| 2026-12-17 | WhatsApp | 2 |  |  | ? | 2027-01-07 |
| 2026-12-17 | T-Mobile | 2 |  |  | ? | 2027-01-07 |
| 2026-12-15 | Google Cloud | 4 |  |  | ? | 2027-01-05 |
| 2026-12-15 | AWS | 4 |  | 0.1 h | ? | 2027-01-05 |
| 2026-12-14 | WhatsApp | 170 | 11,000 | 3 h | ? | 2027-01-04 |
| 2026-12-14 | T-Mobile | 27 |  |  | Change / config error | 2027-01-04 |
| 2026-12-14 | X (Twitter) | 3 |  |  | ? | 2027-01-04 |
| 2026-12-14 | Verizon | 7 |  |  | ? | 2027-01-04 |
| 2026-12-14 | Instagram | 53 |  |  | ? | 2027-01-04 |
| 2026-12-14 | Microsoft 365 | 32 |  |  | Software bug | 2027-01-04 |
| 2026-12-13 | Microsoft Azure | 116 |  | 11 h | ? | 2027-01-03 |
| 2026-12-13 | Cloudflare | 5 |  |  | ? | 2027-01-03 |
| 2026-12-13 | ChatGPT | 10 |  |  | ? | 2027-01-03 |
| 2026-12-12 | Facebook | 200 | 11,000 | 3 h | ? | 2027-01-02 |
| 2026-12-12 | AT&T | 3 |  |  | ? | 2027-01-02 |
| 2026-12-11 | Microsoft 365 | 68 |  |  | ? | 2027-01-01 |
| 2026-12-11 | Claude | 1 |  | 0.1 h | ? | 2027-01-01 |
| 2026-12-10 | ChatGPT | 9 |  | 3.1 h | ? | 2026-12-31 |
| 2026-12-09 | Cloudflare | 41 | 2,000 |  | ? | 2026-12-30 |
| 2026-12-09 | Facebook | 3 |  |  | ? | 2026-12-30 |
| 2026-12-08 | Microsoft 365 | 7 |  |  | ? | 2026-12-29 |
| 2026-12-26 | Cloudflare | 1 |  |  | ? | 2027-01-16 |
| 2026-12-27 | Claude | 1 |  |  | ? | 2027-01-17 |

To change one before it's stored, edit its row in `data/tracking.csv` in this PR: fix any value, set `status` to `store` (store now) or `dismissed` (false alarm), or move `store_after` later.

## Updog by Datadog archive (`data/updog/outages.csv`)

Updog listed 992 detections; 12 were new to the archive and 20 had changed (e.g. an ongoing one that resolved).
The archive holds 1266 detections since 2026-09-08.

Most degraded in the past 7 days:

| Provider | Detections | Total minutes |
|---|---|---|
| Google Gemini | 2 | 115 |
| GitHub | 4 | 35 |
| GitLab | 4 | 20 |
| Google reCAPTCHA | 2 | 15 |
| Snowflake | 2 | 10 |
| Google Android Publisher | 2 | 10 |
| Amazon ELB | 2 | 10 |
| Amazon Lambda | 2 | 10 |
| OpenAI | 1 | 10 |
| Zoom | 1 | 5 |

## Likely incidents (3)
Reported by 2+ outlets or on the provider's own status page.

| Dates | Service | Industry | Sources | Reports cited | Top links |
|---|---|---|---|---|---|
| 2026-12-23 – 2026-12-24 | Cloudflare | Cloud & infrastructure | 1 (status page) |  | [cloudflarestatus.com](https://www.cloudflarestatus.com/incidents/pjzreomy4hq0) · [cloudflarestatus.com](https://www.cloudflarestatus.com/incidents/k05f87xs977v) · [cloudflarestatus.com](https://www.cloudflarestatus.com/incidents/dhbos9v47xo3) |
| 2026-12-26 – 2026-12-27 | Cloudflare | Cloud & infrastructure | 1 (status page) |  | [cloudflarestatus.com](https://www.cloudflarestatus.com/incidents/51k7cxbjprwx) · [cloudflarestatus.com](https://www.cloudflarestatus.com/incidents/v17wnpxzsg3p) |
| 2026-12-27 | Claude | AI services | 1 (status page) |  | [status.claude.com](https://status.claude.com/incidents/vvbkfxvwkx5m) |

## Other mentions (0)
Insufficient corroboration. Check before adding.

_None._

## Unclassified discovery leads (0)
Review the company, customer impact and significance before adding to the watch list or dataset.

_None._

## Sources that failed this run

- `https://api.gdeltproject.org/api/v2/doc/doc?query=downdetector+%28outage+OR+down%29+sourcelang%3Aenglish&mode=artlist&format=json&sort=datedesc&maxrecords=250&timespan=7d -> HTTP Error 429: Too Many R`
- `https://api.gdeltproject.org/api/v2/doc/doc?query=outage+%28bank+OR+banking+OR+Zelle%29+sourcelang%3Aenglish&mode=artlist&format=json&sort=datedesc&maxrecords=250&timespan=7d -> HTTP Error 429: Too Ma`
- `https://api.gdeltproject.org/api/v2/doc/doc?query=outage+%28PayPal+OR+Venmo+OR+%22Cash+App%22+OR+eBay+OR+Square%29+sourcelang%3Aenglish&mode=artlist&format=json&sort=datedesc&maxrecords=250&timespan=7`
- `api.gdeltproject.org: skipping remaining requests after 3 consecutive failures`
- `https://news.google.com/rss/search?q=downdetector+outage+when%3A7d&hl=en-US&gl=US&ceid=US%3Aen -> HTTP Error 503: Service Unavailable`
- `https://news.google.com/rss/search?q=bank+app+outage+when%3A7d&hl=en-US&gl=US&ceid=US%3Aen -> HTTP Error 503: Service Unavailable`
- `https://news.google.com/rss/search?q=Zelle+outage+when%3A7d&hl=en-US&gl=US&ceid=US%3Aen -> HTTP Error 503: Service Unavailable`
- `news.google.com: skipping remaining requests after 3 consecutive failures`
