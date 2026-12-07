# Outage candidates, 2026-12-07

Scan of the last 7 days: 71 matching articles or status entries, grouped into 18 possible incidents.

Likely incidents go on the watch list automatically and are stored in `data/outages.csv` after their watch period. Single-source mentions don't; to keep one, add a row to `data/tracking.csv` (or straight to `data/outages.csv`).

## Watch list (`data/tracking.csv`)

14 new, 0 updated, 0 stored this week. 14 still being watched.

**New this week:**
- 2026-11-30 Microsoft 365 (Cloud & infrastructure), stores on 2026-12-21
- 2026-11-30 ChatGPT (AI services), stores on 2026-12-21
- 2026-12-04 ChatGPT (AI services), stores on 2026-12-25
- 2026-12-01 AWS (Cloud & infrastructure), stores on 2026-12-22
- 2026-12-02 Wells Fargo (Banking), stores on 2026-12-23
- 2026-12-07 ChatGPT (AI services), stores on 2026-12-28
- 2026-12-05 Chase (Banking), stores on 2026-12-26
- 2026-12-03 Microsoft 365 (Cloud & infrastructure), stores on 2026-12-24
- 2026-12-07 Claude (AI services), stores on 2026-12-28
- 2026-12-01 Chase (Banking), stores on 2026-12-22
- 2026-12-03 Cloudflare (Cloud & infrastructure), stores on 2026-12-24
- 2026-12-04 Instagram (Social & streaming), stores on 2026-12-25
- 2026-12-03 T-Mobile (Cell & ISP), stores on 2026-12-24
- 2026-11-30 Claude (AI services), stores on 2026-12-21

| Incident | Service | Sources | Reports | Duration | Cause | Stores on |
|---|---|---|---|---|---|---|
| 2026-11-30 | Microsoft 365 | 14 |  |  | ? | 2026-12-21 |
| 2026-11-30 | ChatGPT | 9 |  | 0.2 h | ? | 2026-12-21 |
| 2026-12-04 | ChatGPT | 7 |  | 1 h | ? | 2026-12-25 |
| 2026-12-01 | AWS | 4 |  | 0.1 h | ? | 2026-12-22 |
| 2026-12-02 | Wells Fargo | 4 |  |  | ? | 2026-12-23 |
| 2026-12-07 | ChatGPT | 3 |  |  | ? | 2026-12-28 |
| 2026-12-05 | Chase | 3 |  |  | Software bug | 2026-12-26 |
| 2026-12-03 | Microsoft 365 | 3 |  |  | ? | 2026-12-24 |
| 2026-12-07 | Claude | 2 |  |  | ? | 2026-12-28 |
| 2026-12-01 | Chase | 2 |  |  | ? | 2026-12-22 |
| 2026-12-03 | Cloudflare | 2 |  | 0.2 h | ? | 2026-12-24 |
| 2026-12-04 | Instagram | 2 |  |  | ? | 2026-12-25 |
| 2026-12-03 | T-Mobile | 2 |  |  | ? | 2026-12-24 |
| 2026-11-30 | Claude | 1 |  |  | ? | 2026-12-21 |

To change one before it's stored, edit its row in `data/tracking.csv` in this PR: fix any value, set `status` to `store` (store now) or `dismissed` (false alarm), or move `store_after` later.

## Updog by Datadog archive (`data/updog/outages.csv`)

Updog listed 1132 detections; 1112 were new to the archive and 20 had changed (e.g. an ongoing one that resolved).
The archive holds 1112 detections since 2026-09-08.

Most degraded in the past 7 days:

| Provider | Detections | Total minutes |
|---|---|---|
| Google Cloud Vertex AI | 15 | 300 |
| Facebook | 21 | 290 |
| Google Gemini | 5 | 145 |
| Salesforce | 6 | 135 |
| X (ex Twitter) | 1 | 115 |
| Google OAuth2 | 14 | 100 |
| OpenAI | 3 | 80 |
| Mixpanel | 3 | 20 |
| Snowflake | 3 | 20 |
| Amazon S3 | 2 | 20 |

## Likely incidents (14)
Reported by 2+ outlets or on the provider's own status page.

| Dates | Service | Industry | Sources | Reports cited | Top links |
|---|---|---|---|---|---|
| 2026-11-30 – 2026-12-02 | Microsoft 365 | Cloud & infrastructure | 14 |  | [Wisevoter](https://news.google.com/rss/articles/CBMiigFBVV95cUxOc3NTZG4zSVRjNDFERUhTeEMwQnJfb3IwaHNxRFhyRUJvX1g3bzVPOEluTzd1dkllSU5oT3lkR2pvdjNycXJDWWxDU1RWTWxkTkNqQ1ptY3k2QzRYVHZGT3hNTzhvaUlEV2c1enU2dWJEdFhOYTRQUjc3Y2xPMDdzaUQyWjNCRjNKVXc?oc=5) · [beninwebtv.com](https://news.google.com/rss/articles/CBMijgFBVV95cUxQLWtKTHFpTS1WNjI3c2FaZTNsb0g1cUlQWUNTVE5IZnltbUw5bzJ0LTFWUWJlZFd4M25lbXFaTjAxbGk5QXlzMWo1SHVnc0dOczYxLTh5YnIwbkNqSF9HX1BuSXpYZzE1MTZaZkFlNTllZmJOQXFEdGd6ejh0SDhVcXNySnNfd3BtZFZLbFlR?oc=5) · [Traders Union](https://news.google.com/rss/articles/CBMilgFBVV95cUxPZWRsb0Z3a3pBUnNTQlUtVjczS2s4ZUJNbWJFVEdIaTk1N2hfdERTeFFvZUNMMm0wU0ZNMVJFa3JMdVNDNnlBelg1V3VWWUVwRlR6UXdMRVRValMzeG03ZEpJTDhuZEhQQjdRdERYYzlSc0tYa2xyVVhENV82Wm5vdjc1cU5ueE52b0IzbWJwU1VGVF9OSWc?oc=5) |
| 2026-11-30 – 2026-12-02 | ChatGPT | AI services | 9 (status page) |  | [status.openai.com](https://status.openai.com//incidents/01M8Q3A3E2TK4QGQPWT2TBS7YZ) · [status.openai.com](https://status.openai.com//incidents/01M8PEZ6ST0071XMVZ4067FTR0) · [Revista Merca2.0](https://news.google.com/rss/articles/CBMi0AFBVV95cUxQbUFQZmdHaXdoeU5kMmMwR2VwVzBHNmViMWZnTURVMEgtNlpzQnQyMU16LTQwai1EZUQxdGhLcEc0Y19IXzBqanhkNnpZTHludnNESlh3SFcyYTE4SDBFY2phUXQwUmdtSHhvamY0MlVMZzRGYXE3djFwbXBxdjF6WEk0YmJTdFdiajFSZnBXdWpGU25vY2VxdHdpVEIxZmVKS1o1UGlOdHN1d2NtM1VoMlozekdlZFJhTjRRSlNyU0VXdWJGeVJ6dE9QUXNpRVhK?oc=5) |
| 2026-12-04 – 2026-12-06 | ChatGPT | AI services | 7 (status page) |  | [status.openai.com](https://status.openai.com//incidents/01M917EE0Y1DMFPWYC5PNV4KP1) · [TipRanks](https://news.google.com/rss/articles/CBMiogFBVV95cUxQNnc5QUE3WFJPMlNTRklaQ1o3Snl3MklUbTZXNlltQ1ZidXhBNG9jcU41QjExUTZFM3R3RFBidHRKRlJiYTJ2ei1LOTNwdmFocmV2M3NEQVE0eWRCTzZCQVpKYWdUUDZieHJxTmZXR2ZleUZNRFZ5UWY5aVdWVXN1Z094TEs1T3dWLXdEQTV5TnB4LXV2VGQwbkpMRDk0YkIwWVE?oc=5) · [status.openai.com](https://status.openai.com//incidents/01M91KSA0G2CSC3N9HSRBXSWJC) |
| 2026-12-01 – 2026-12-02 | AWS | Cloud & infrastructure | 4 |  | [The Economic Times](https://news.google.com/rss/articles/CBMi_gFBVV95cUxPcXctTDNWdWQyTkd5RS1ldldWczRuM0J6RmZLR0k2bl82WnhlTmJMeGlDdG5QQWI0UHVKakt4b21tRGJYaTg3bE9sa1dmejVVZEE1MzB6WHZZdFdnck5fS2VJTUNiZk5MNmtqbmpmUmFvTXpfdkx3WVEzbF90bjVlU0drUW83X3lQUHFtV2pqMVJuZlE4cDZpeFk0UnJHbi1WVlJ3dTVUZmhvd1E2T1Itc0h3bXh5REMwcVZhU3AzVVB3bzd4UHhFUXVuNzJsTGxtemxIZkxhRXZZVFNuVUpBbGV0X1h2elc1RmVGUE56Mmw3WEQxLWRUcGRNU19Td9IBgwJBVV95cUxNNmpIZmN2VW5tMFN5eU85TllMWl9pdFVtM0hlay10VW13M0pVLXhDMmdFR3drcFhPbDFZcTlUMVllMHFyV1NNM0FoUlZiN1J1Snp4ZGQ4TkZRZDh3SXc1RDdwRHZ4UkdtMHF2WnkzbEhueV9UTHhTTTJGS0tFRUllLWJyV191eGhaUmhLVmJlTF85RHUtT0otVWoyVUtQVThTalQxZnhZR2w3ckhieTh5RTFiajdFbFV2MG9XRmV4dWp3ZnpXRThLdkpfcWowRHZZZVVSMDNEVnVJZDhPcERDbWJiUHJGUHpsbXpRV2tkY0tUdUUyZXk4NEF5b3JkMjZGbjJB?oc=5) · [SiliconANGLE](https://news.google.com/rss/articles/CBMiigFBVV95cUxOUWV1dnZZNy1ZN19wNG5tbTBxdXd4ejNSazUtWmgyVXp1MEdHYzY3VDdiUzc5VTBOY3VlbkxKWExrWGw4dXpZY2oxX0E0OTZIX3NNcEpaREE1UzNjY3dkZW1hYjh0VWoxbnNOaWp6Vk1ZN2luSnJoM0lhTTFpWnBMQWQzc0NaM2c5T1E?oc=5) · [Bloomberg](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNOXBpemdTZE5KdGtUcFhSVGdpVTVuMWtUUW90TC1xWDFRRzN3NGc3WkxLXzZUTzlzVEtQVlZMY0E4Q1FueHVmd0VOM05yREk5ZE5TR1BwR0hXbVFfTUhId2hBNjNTVWFkY0NlUTlFTnhvTnNxTzZ3QUtrS1p1MG9YTFlEYUE3aTA0SVFtZHY4UjFZNHh4Q3E1U3VKRlUtd05EQWtPa1JMT0pJaTA?oc=5) |
| 2026-12-02 | Wells Fargo | Banking | 4 |  | [Wisevoter](https://news.google.com/rss/articles/CBMiigFBVV95cUxOT05iTWlfaXF0a1ptNmpscHNfRTJ2dzFFZm5BRG9XUDVrMlNIcGxxYUlweF9HSnl1T3pKMHIyNC1jWFhyV21yYlNXVGQwY3I3QlFqT05VSXdLYkM5dG1KbTBXMV9ZbkZxLV9HX0ZVM0Z3aW02YWdfVVVHT3MzYkpUWUI3VHZxTWVaU3c?oc=5) · [The Sunday Guardian](https://news.google.com/rss/articles/CBMiywJBVV95cUxNRmxSdEpQUFF2MTJzRkx6OGF2bnlaSkNMUDZyRkNhTzgzLWVPVVRFZWo4X2VrSkVmRXJNVHM2SEJOb0VrSDZkbHlZWkJqNTNmZjBxRGlOU1hTNmd0My04b1BkTUd4RWRHYm5kblNzTmtpRU5Pd2JZLUNRQ0ZIOWlCMmM2U0JNbDVPT2huZmJ1ZG1QNGhSS0IyWkNQYUxwcXpPV2RET1Y1cWFqdmJrWjI2WnUtOVNvdkxrZ3h3SWtXeVZBaVczeTdibnhMdUxSQXlqNFJvYVNFYjRlX2Z4WUowUVMwdUlUZVBwU1NEVzVQanpUcjhzcndfbFJDcXJBXzVuWUhQbEdfUURWTXVFTmhqX01WQ2pVTDBSQU5CNGRQMjFkWldiQmxoOUNSR0NabkFtZHhuYkUxdjZFbTc0aW1EYWRrbE9aS2x0Wi1R0gHQAkFVX3lxTE9SbFV0b0dsa2RMcjRrNkstUUY2V05IdFlFTDZNNlFaYXBKZFhtM2RDVDRIeGtqbDNrQXFlU01DOG43ZmtlWW0wVjgweWd3R2p4Ty1UYTcwN3I1RE9xMVhrYXdqRWpUV0dCRkdIOTFkUW15WVVEdkFvY3YyX0NHM0Y0YUpLdFZxRUlhM0hqaE90MXdMM0RveWZhcUtkVEZIQV9EWU9DcXUyR2hqUjNhdF9NbTMxb0VIaU9EMmlOV0F5WjFSYUNRQ1JIQ1UxQkp5Nm03RXpLMHd5QTJQa0dyOEF4WnR5VXBLdWhyMlBYSkZ5VmQ0bHNpdk0zR0d6M0hLREFNVlpMN3pQc1N6NDRBcXd5MGxZLVlqM1RkRURSZHRPME84R3ktRnJFR043dnNSNWh0bU1MUDVGZ0pwcXhVNWE3THVZUHdTWVlyeHpsVWwzLQ?oc=5) · [Speaks Media](https://news.google.com/rss/articles/CBMitwFBVV95cUxQMnpLNmh0NDhrdFJTMHJCUjNRTDNjR1VCaGdZbU5NZXNhZTRka2RnVGdFVmJuSF90NWxLNl9SNkxlNmF6cmw3R2dKejR2eGQyRjJsTWpUTVF5a29jXzcyWEYzYVMzODR2N0JyOGNfaW51Nkp1QzdBNU1kVjFWRjBGVW1ndmI0T2tBTXV0TU5qdWVLbkdzMmVTVTlyTW1TQk9hbWVObjhuZ2FQMGV0S1JmNlhMdEd3aHM?oc=5) |
| 2026-12-07 | ChatGPT | AI services | 3 (status page) |  | [status.openai.com](https://status.openai.com//incidents/01M9771AXPCZWVY3RR7NRE11N6) · [The Mac Observer](https://news.google.com/rss/articles/CBMijAFBVV95cUxQQjRfOHV1QVlheW92Y1Z1R2dJblZFazJFNXlwbGNNWHBqeG5RbEo3cWk3NmNNamtoSE9GTU9NeTBXbHZXZm5IUlVEOERFVERhTHNjZTdxYlBkRlFoZ1BQaGlQb3d3MU9HNGUxQzFUYTg1dXhabTB4UEcycGJhUUJWYkVIVTJZb0dYUnBsQg?oc=5) · [Invezz](https://news.google.com/rss/articles/CBMimwFBVV95cUxObTJPU0ZBblJjLV9aNzdxRGtMSmhlYW1qb0Z5XzYxU05BUTg4MlVHTFo3QWh4Y0ZrTUZ3amduX0JOZmNZOEdjRlJ2dmdhUlNWUDRVQmtzUXpGSUs3T1lReEt2TERoVGtrOVU5LUZuSlBiY3dxUUlTZkxDRkpSV3N5SGMyOTVXVUhqYWlOTnBNRWszNVRoR2JWeGVVQQ?oc=5) |
| 2026-12-05 – 2026-12-06 | Chase | Banking | 3 |  | [Nacionale](https://news.google.com/rss/articles/CBMitgFBVV95cUxNeGt4WDBpa3VUVjkyWk0wbkw4dGxuR2p6VjVuUm9xamdMdFJMRlp2RWwxRkpXcGNaV1IxUVNMc2FVMDdZeEdxN3NTYnNib2EteUhkeUtsQ1pjak42VUF3b1k1T3JwWm5PMkh1MmZWRk5waG9YdTlDZk12RElHQmJwWms0UjY0VWM3VUZsM0ROajlQUnZVQmU3Ujd4Sm5kd09INjNlQzhPWFNxb2xYOUtqUklySko0QQ?oc=5) · [Yahoo Finance](https://news.google.com/rss/articles/CBMioAFBVV95cUxPYzdHOTdlNHZLT3pKSjdPa3FIQmNSRnRhemFPbk4xQnl4VG0yU3NuYUYwNG05eTdaUW9WRExGSUtza1ZheXlycXRfMnZvVmtQQzg1MW5vYkh4a3lEUTM0X3F3eTVhM2NBRVdjb0VwMlUwX2hCVGtwVTd1SzhOR1VINkhzMmZFVS1od1FwNndlQzdobnBUVnVLY18zMExjUXdq?oc=5) · [Fortune](https://news.google.com/rss/articles/CBMid0FVX3lxTE1nNTg1VldpWXQyYUVqMTFMcDJkVWNHTXhMZUltU01MLWlmZExSTmVWUXl1QjViLUxUOGZjN21QWmY4YzdBd1JMcW9ybDJTZmlOSThvNFlobDAtWERNa19paV9nS0RoeU8xR0VTamtKQ05LckF4MndV?oc=5) |
| 2026-12-03 – 2026-12-05 | Microsoft 365 | Cloud & infrastructure | 3 |  | [The Times of India](https://news.google.com/rss/articles/CBMiqgJBVV95cUxOdXZCek5yeV82WlQ3QXdJNVMwX1R3TXAwRFlKR2NlazFnRDVxckFBRlNRem5zUzNyOFpvUTc4amlaSmZMcUZ1V3k2S3k0azhHcDNYb0ZwY0NLUnQ5WU54T25rbmJWSG9sVTljQkVHRkhUTjhZdzBEcEtkWXZmZ3N0OVRVeGQwM3RDdUJXUkk5TkJMRVlBclVONnpCQTVKX2VORUlTdHVhS3BEMGpmTkpTbklCRmRuU2xtcjNXbnplVVBRS3AtNzZPVnozS192czdVdElLaXZuNnMtNE5MZ1JWenNrYlZ0U1VuX1E3V21wM0VvSnM5bWFKNy12OVlGOW5mVkZMVW1FbVpSWHlNb2RpOVJRZlJ4OGYtNmtRMUx3aF83eVE5WlZMbkVR0gGvAkFVX3lxTE5zTW5CZ1ZOc3h0aUw3WHBubm5oX3Bzcms3OXRBemItNkdvMjJlbUtVNVI1NzhUcWxnbXRldkZ3OTl2ZHBocFZfNUFneVQyR3NRUi1aSjJJVGVwd0pRODhMSEg2OEtHdk1KQ1B3ZVdwZzU5NGk4djQtYWR3V3dycVJvRVNfaWctcUg4cnRJSVVPYzZ0SVcwVXF5UV9KRDUxVVJLSW5yTWxSQjdhUUltZThHcFVSbUNoYUFUdDNLUHNLUU9LT1k4UU9va2lESVFvUkE3dXZZZmZOWUxIdHpTcWx6UDBtNm1iT2tRbW83c1U1cnFSQVk5Y0hlck9NbGVHVmYxTTF6WFVLOG1iRVVlWVVyb2NlbzVwcUd5QWhpaWc4TEVUT09lbmZDVGM5YzBoVQ?oc=5) · [Pluang](https://news.google.com/rss/articles/CBMinAFBVV95cUxQcmdYRVl6M2otM1lTTjhnWkg4TEZEM0dvTzIxODdpenJXY3VuUXZ5eDRhQ0dWSFpqRXc5dHV0cF80U0NZMkpQMUlHb25ILW5IQnNRc1RqYTNEMlhwSFBCUG5CRXd1LXFvMUc4YWh3dlg1cjBEQWstaWR6eFA2czZvYVM3cnhEQnBUb2lySl9oVjZXc01NZzBjT2dFeEY?oc=5) · [Bénin Web TV](https://news.google.com/rss/articles/CBMilgFBVV95cUxNUVhNeEFUdzNwbWk2QV9lZUNxVTFHMlNYOFZ1aXlsVEtrdDk0bzF3MUVPalFrdlNyQlR5NVMzcjFGNU1tMTJranBuX21MR2ZscXBacXUxaVFsOGVSTzJfZGxnR0VHSDdhS08tTnNib2gxMWpIZDhWT292NC01VFlPSEhTeGhMcTZsLXBZTFpTMkZvLUNCbFE?oc=5) |
| 2026-12-07 | Claude | AI services | 2 (status page) |  | [재경일보](https://news.google.com/rss/articles/CBMiYkFVX3lxTE9fOUZUemNBal9hZ0gtRGJ6OUIydW9STTR5cW4tVG9pbGV0U3BiMW5hckdwSU50UVNJajRVamVFOWhIc1NvWDZCZmNXN3l2dGlVdXFVckRkc2x5WExwRVBpb2dn?oc=5) · [status.claude.com](https://status.claude.com/incidents/ghh37vs48662) |
| 2026-12-01 – 2026-12-02 | Chase | Banking | 2 |  | [Fortune](https://news.google.com/rss/articles/CBMijgFBVV95cUxOQzNxdlJieUxtSmstbTBqc3N3SWlxV1EweE9ZRUhDaW9KdE4weTdEeHpsQlNwcEFVcmt5YmVLYVNwZ2tRSWR2eU9wdnltOVUzNkZpOHNyb3YzMzFLMlRhNVF1Tk5uUEdycjJUVm9ESFRmeUNJNVJuQk1HNGpqMGxRTTNhTWkwdXp2bENyN3ln?oc=5) · [Speaks Media](https://news.google.com/rss/articles/CBMitwFBVV95cUxQMnpLNmh0NDhrdFJTMHJCUjNRTDNjR1VCaGdZbU5NZXNhZTRka2RnVGdFVmJuSF90NWxLNl9SNkxlNmF6cmw3R2dKejR2eGQyRjJsTWpUTVF5a29jXzcyWEYzYVMzODR2N0JyOGNfaW51Nkp1QzdBNU1kVjFWRjBGVW1ndmI0T2tBTXV0TU5qdWVLbkdzMmVTVTlyTW1TQk9hbWVObjhuZ2FQMGV0S1JmNlhMdEd3aHM?oc=5) |
| 2026-12-03 – 2026-12-05 | Cloudflare | Cloud & infrastructure | 2 |  | [HackerNoon](https://news.google.com/rss/articles/CBMihAFBVV95cUxNS0p3aFZTSldIQ2VCcUlTUWNGUWdSamhGZEx2ODVBXzczczZKalp4aUFpM2ZYdzJDaHpXSEdNbHV0UzR2TTQyRmNyN1VCRmZ3a0UzeTRUM1RLSzk2eTF3NUNVLWN0LUpKNi1FZjJ6MWxpa2ZGaHA1bEFsdm5HOE1xQlN4eVM?oc=5) · [varindia](https://news.google.com/rss/articles/CBMiqwFBVV95cUxQZm5MNmstZk8tZTN3M3hTaEpYRW1QdTh4dnNFS0dlTHlFdFRDc1RRd0p5WThLS3RzY2FvcXpJcXNwLUxwMzJpak4xS0R4bndlV21NUllRc0g5eEd4d2NlYzJLblV1OC1VUTZFa09qM2s3UHRwcW9vam94aTNZODZSLXhRdk9ETlM3QjVHbFVjTHdjSFZKdmpZck5jUGZTUUZ0eGRMYjRoRG5VX0E?oc=5) |
| 2026-12-04 | Instagram | Social & streaming | 2 |  | [재경일보](https://news.google.com/rss/articles/CBMiYkFVX3lxTE4yUmdKQUNzRExDV2VKZnhEZUhMUXhuaWJoT2VfOWRyMUlBVXF1OFE1X3lYRU9aX2RyUzhIdS1ldUVZbXh5M2ZMQ1liRmI5blFVSW5aZm9ab2dHaldIalltNDFn?oc=5) · [GV Wire](https://news.google.com/rss/articles/CBMihwFBVV95cUxNN1hnWGI0OFVnLVFZb2dfZTlJNUxIMnQ3aW9nQUZyd1VabmswRDBhUXhjS0E0em5IeDR6S1YxSXEtMXZNY1RaZS1mNkFMcnpISEpuSmJmNlBCei1ja0NRMnNVWGRaRURCSmxVWlF3YW1GMFlfbXVZVDM1Tmxhd0RKS2dqSzVyUk0?oc=5) |
| 2026-12-03 | T-Mobile | Cell & ISP | 2 |  | [TradingKey](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOQkZHQ2RZTmctRlJweXBVTzZqSHd0NHc2N3lXOWRUZFBrX1dROWtodVFIdGF0bjhCSFhSdlRxM1lGMTdVd2FIZkZSQmQzNmRFRFQ3eHJ3TkhFSE1oLS1CLVhsWEtsdmp2c2FBblF3eVJLT3Y5bnF4RzRqVmlYUk9ndU01YVY3ZTR2bmEw?oc=5) · [Mashable](https://news.google.com/rss/articles/CBMi1gJBVV95cUxPcTU2NWdRTDRYNGt0cmVvRXBIenJtY1RMVXFnTmdKYUdYa1BCVUdjdXNwSEVVQUR0NWlPY00tZEVlZEZuWUU5Yk5XM2UxRlFhb0xKcHh6YjdoLXloQVhqWkxqX0dKa2pIWUYxT0d1NE1GZ1ZVd2k0ZEhtOFJQRXBsVmdxRjlpX3RYUUNYRktUYV9wU21ua1ZfTFR3Qm45aXlJVG4zakVzOV9CRTZ4VElmbFZsNTRHN19xdFp5d2xwSEdhUWlHdUtXYTIyNFhYQXBzYkNJRzBXNl9vaVlvcXotbFZUMGR2ZFBad3daNS1XSTJuYWV5bHVUS2tsOXJaYjlESzFTQWFRMGJyQmVaR2NYTHVvRVIxaTdHVnZ0bFNETVFsc3NzZDZxdm9FbmwzV1RCTnpGUWRFU3dScHlWczd1ejdtYk5IY25FNGdCTUViSkxJTTdGTkE?oc=5) |
| 2026-11-30 – 2026-12-02 | Claude | AI services | 1 (status page) |  | [status.claude.com](https://status.claude.com/incidents/3vbyqgnswwxq) · [status.claude.com](https://status.claude.com/incidents/fm226sc92blq) |

## Single-source mentions (4)
Often minor or local. Check before adding.

| Dates | Service | Industry | Sources | Reports cited | Top links |
|---|---|---|---|---|---|
| 2026-12-04 | X (Twitter) | Social & streaming | 1 |  | [The Sunday Guardian](https://news.google.com/rss/articles/CBMioAJBVV95cUxPRWVSRDN5MW9XMWt6OEYtaUV3cG0zc053TkRyZFdzcGdVT2xhSkJJamdWZ2tzbmtBZmJDYmIyWEowc3VIdEZRczFyYWZDNkJNN3NqN29oY1g4QXVkcWE3ZlVET2Y4alUxUnU4UXVQWE5CY1VOTUp6LWlIUUs1NjlTRzNLU3ZBaHNCTHVvRXpLajU0NVB3Q1pUNDR4SDE5RHl3TzFWVUliNDhtSWdRa1ZsRVM3SWJ2WTZ4emJSWmRSamh2Y3pmX0FBX2NvcllGcTNWR3NYM1BJcEl2d1dxMGduRkMwR3AzVFN6Ul9WU1J2RUFnUFhzMGVja3JjYVhMNXZIWVRFM1JEWWtEMnVMWUFETjE5eEo4OVVDYkV5aDdRMEHSAaACQVVfeXFMT0VlUkQzeTFvVzFrejhGLWlFd3BtM3NOd05EcmRXc3BnVU9sYUpCSWpnVmdrc25rQWZiQ2JiMlhKMHN1SHRGUXMxcmFmQzZCTTdzajdvaGNYOEF1ZHFhN2ZVRE9mOGpVMVJ1OFF1UFhOQmNVTk1Kei1pSFFLNTY5U0czS1N2QWhzQkx1b0V6S2o1NDVQd0NaVDQ0eEgxOUR5d08xVlVJYjQ4bUlnUWtWbEVTN0lidlk2eHpiUlpkUmpodmN6Zl9BQV9jb3JZRnEzVkdzWDNQSXBJdndXcTBnbkZDMEdwM1RTelJfVlNSdkVBZ1BYczBlY2tyY2FYTDV2SFlURTNSRFlrRDJ1TFlBRE4xOXhKODlVQ2JFeWg3UTBB?oc=5) |
| 2026-12-04 | Grok | AI services | 1 |  | [재경일보](https://news.google.com/rss/articles/CBMiYkFVX3lxTE53TkJhSjNON0ZDc09DOHA3a3JzQVFPcUZLT2NoTnhZQnpobXVaVXQyamVISGZ1UVA2TjVwZFFaSmxVazhCTEhPNUpMS3RCZVFNZUZMT3Z3MlRubUp2RGZlR1lR?oc=5) |
| 2026-12-04 | AWS | Cloud & infrastructure | 1 |  | [kalkine.ca](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQQ3ZLdVM5VndIQzlfYTF4UzNCZ2hYWFc2WExZOWs1aVg1UFAxWHRJU2FhNjlXOWRBS1NraGUtYnpWSFlDQlVxQ2hWeXA3Ty11b2tuV0RJandQcGZLbklDZ0ozZ3JKN0Z6OUpndDl5X3h4dVdoaGhTYkc1MUVjcnpMbG9YdHNRTWU5YzVXSk11WnJ3VFc1Q0tMZmswbWI2cTBqZ2drMDlhbVhlQQ?oc=5) |
| 2026-12-01 | Shopify | Payments & commerce | 1 |  | [Shopify](https://news.google.com/rss/articles/CBMid0FVX3lxTE11Q1E1Q3A1VXNKU21CNkRVdXRjVnMtNXUxbWhlQkJzQnBURnlERC1LVFNOM1lEdlZkR1lDcFJ5dy10UVFqMTlKVVFBeHpuX0FRMElpeWlZeVlObkZrNnhfQ0hpSDdjbVVwMzZwM0lIMFFzd3p1NV80?oc=5) |

## Sources that failed this run

- `https://api.gdeltproject.org/api/v2/doc/doc?query=outage+%28AWS+OR+Azure+OR+Cloudflare+OR+%22Google+Cloud%22+OR+%22Microsoft+365%22%29+sourcelang%3Aenglish&mode=artlist&format=json&sort=datedesc&maxre`
