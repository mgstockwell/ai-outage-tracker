# Outage candidates, 2026-12-14

Scan of the last 7 days: 660 matching articles or status entries, grouped into 24 possible incidents.

Likely incidents go on the watch list automatically and are stored in `data/outages.csv` after their watch period. Single-source mentions don't; to keep one, add a row to `data/tracking.csv` (or straight to `data/outages.csv`).

## Watch list (`data/tracking.csv`)

14 new, 6 updated, 0 stored this week. 28 still being watched.

**New this week:**
- 2026-12-12 Facebook (Social & streaming), stores on 2027-01-02
- 2026-12-14 WhatsApp (Social & streaming), stores on 2027-01-04
- 2026-12-13 Microsoft Azure (Cloud & infrastructure), stores on 2027-01-03
- 2026-12-09 Cloudflare (Cloud & infrastructure), stores on 2026-12-30
- 2026-12-11 Microsoft 365 (Cloud & infrastructure), stores on 2027-01-01
- 2026-12-08 Microsoft 365 (Cloud & infrastructure), stores on 2026-12-29
- 2026-12-14 T-Mobile (Cell & ISP), stores on 2027-01-04
- 2026-12-07 AT&T (Cell & ISP), stores on 2026-12-28
- 2026-12-12 AT&T (Cell & ISP), stores on 2027-01-02
- 2026-12-14 X (Twitter) (Social & streaming), stores on 2027-01-04
- 2026-12-14 Verizon (Cell & ISP), stores on 2027-01-04
- 2026-12-09 Facebook (Social & streaming), stores on 2026-12-30
- 2026-12-13 Cloudflare (Cloud & infrastructure), stores on 2027-01-03
- 2026-12-13 ChatGPT (AI services), stores on 2027-01-03

**Updated this week:**
- 2026-12-04 Instagram: +137 sources, duration 3 h
- 2026-12-07 ChatGPT: +34 sources, duration 24 h, Updog: 4 detections
- 2026-12-11 Microsoft 365: +6 sources
- 2026-12-07 ChatGPT: +1 source
- 2026-12-05 Chase: +2 sources
- 2026-12-07 Claude: Updog: 1 detection, duration 0.1 h (Updog)

| Incident | Service | Sources | Reports | Duration | Cause | Stores on |
|---|---|---|---|---|---|---|
| 2026-12-07 | ChatGPT | 38 |  | 24 h | ? | 2026-12-28 |
| 2026-12-07 | Claude | 2 |  | 0.1 h | ? | 2026-12-28 |
| 2026-12-05 | Chase | 5 |  |  | Software bug | 2026-12-26 |
| 2026-12-04 | ChatGPT | 7 |  | 1 h | ? | 2026-12-25 |
| 2026-12-04 | Instagram | 139 |  | 3 h | ? | 2026-12-25 |
| 2026-12-03 | Microsoft 365 | 3 |  |  | ? | 2026-12-24 |
| 2026-12-03 | Cloudflare | 2 |  | 0.2 h | ? | 2026-12-24 |
| 2026-12-03 | T-Mobile | 2 |  |  | ? | 2026-12-24 |
| 2026-12-02 | Wells Fargo | 4 |  |  | ? | 2026-12-23 |
| 2026-12-01 | AWS | 4 |  | 0.1 h | ? | 2026-12-22 |
| 2026-12-01 | Chase | 2 |  |  | ? | 2026-12-22 |
| 2026-11-30 | Microsoft 365 | 14 |  |  | ? | 2026-12-21 |
| 2026-11-30 | ChatGPT | 9 |  | 0.2 h | ? | 2026-12-21 |
| 2026-11-30 | Claude | 1 |  |  | ? | 2026-12-21 |
| 2026-12-12 | Facebook | 144 | 11,000 | 3 h | ? | 2027-01-02 |
| 2026-12-14 | WhatsApp | 128 | 11,000 | 3 h | ? | 2027-01-04 |
| 2026-12-13 | Microsoft Azure | 45 |  |  | ? | 2027-01-03 |
| 2026-12-09 | Cloudflare | 32 | 2,000 |  | ? | 2026-12-30 |
| 2026-12-11 | Microsoft 365 | 19 |  |  | ? | 2027-01-01 |
| 2026-12-08 | Microsoft 365 | 6 |  |  | ? | 2026-12-29 |
| 2026-12-14 | T-Mobile | 5 |  |  | ? | 2027-01-04 |
| 2026-12-07 | AT&T | 5 |  |  | ? | 2026-12-28 |
| 2026-12-12 | AT&T | 3 |  |  | ? | 2027-01-02 |
| 2026-12-14 | X (Twitter) | 2 |  |  | ? | 2027-01-04 |
| 2026-12-14 | Verizon | 2 |  |  | ? | 2027-01-04 |
| 2026-12-09 | Facebook | 2 |  |  | ? | 2026-12-30 |
| 2026-12-13 | Cloudflare | 2 |  |  | ? | 2027-01-03 |
| 2026-12-13 | ChatGPT | 1 |  |  | ? | 2027-01-03 |

To change one before it's stored, edit its row in `data/tracking.csv` in this PR: fix any value, set `status` to `store` (store now) or `dismissed` (false alarm), or move `store_after` later.

## Updog by Datadog archive (`data/updog/outages.csv`)

Updog listed 1132 detections; 81 were new to the archive and 41 had changed (e.g. an ongoing one that resolved).
The archive holds 1193 detections since 2026-09-08.

Most degraded in the past 7 days:

| Provider | Detections | Total minutes |
|---|---|---|
| Google Gemini | 7 | 560 |
| OpenAI | 10 | 475 |
| Facebook | 10 | 330 |
| Google Android Publisher | 26 | 210 |
| Atlassian | 2 | 120 |
| Google OAuth2 | 4 | 85 |
| GitHub | 10 | 80 |
| Databricks | 1 | 50 |
| Amazon ELB | 4 | 25 |
| Anthropic | 3 | 15 |

## Likely incidents (19)
Reported by 2+ outlets or on the provider's own status page.

| Dates | Service | Industry | Sources | Reports cited | Top links |
|---|---|---|---|---|---|
| 2026-12-12 – 2026-12-14 | Facebook | Social & streaming | 144 | 11,000 | [ETV Bharat](https://news.google.com/rss/articles/CBMi0gJBVV95cUxNRlFQR3dETm1haFZuaWpHdFdSOVN6QkpIZW5YOXVFQWdXdnJrVHJnU3dzT19Oc01YYnBVOWNtZFR5OFgtS25oeG0xVFowMzBsVGtCQlJlM1AxSGtxVU9falVGVTA5SV9taXpibHBiNWhvcXNKQlhHZEUxbHcycGhhV3J1TEVJeDRSN2lYek1OTk53dHFRcU1nMy03LVJfTUFCWUc1T1Rsbk5xZkFoamhpZlUyem9GWUlFcnlPOFo2TTdkQVpJUlY0amg5ZndMNXJabmppVDRHbVlQRTdMVDZTejRFQnZ6a3ZzS1BWSVIxcGVPeUtjZ0otUV9CWkR2MDBGdEY4amc0UzA5b0ZkQjdOLURUS2NBaVFXNERUS0hyMGZ0STl2UkUtODBNMF93akxmZDlTTHR6eVhwYWhBTGdPX0ltMVhvcmg5VE1Xa0c4VzBVQdIB1wJBVV95cUxOU1kxSW1uQThoR3ZTMjRTX0VIUEQ2eDJmMmpCc2FpcGNkYmltQmZMeS1Cd3p4Vk1ial82bjQ1X3ZCdHZ2MDBkemJPbGRHQ2dzLVg1SlNBVC1pbnF0SmJrYkdEZUdsY0t3bm85Smp0aVNRWWh0U1QzbWVsaUE2UmFhT3lQLWhQSHU1RWY2d0xkcmpyeDlNNHFkVUNqbzg4ZXJ1R0dRanppNUFMX0NwN09BQmZaMjJxM1AtVUJyVll4amdjR3dTM3JJSkZfNEJuTWVEWWtZNUZoM1ZWeHhOdHdmc1FOZ1p0RWdoWG5BRUdlLXZ1eEl1NW95VFRCalBhaFZ1cDJBbWstSm1lRHM1RW9MMG1INXJJOFMwLWpSR1ZnaUNvZDF0WmRRY2VwR1R2dlplYTcwd0pxRFRjRXdkbnJfRFZCVHlkeFRkSDBwZzN2M3RMak92UnVN?oc=5) · [조선일보](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPeTR5NEltTTdyV2xhZHgxVjBWWG1CSFlRRm9WN09TQXl1VG5yUkhBQ01GWF92Zm1vdHhlOC1lNUdfX0xjRno2RE1YQlc1Y0NWV3VteDRxVHpLRF9LQmpNejgtZDBqWnlxTlE0MzNyNEFOcnJWVjYzaEFUUl9EN19jd2k1OFVPSzNQ?oc=5) · [شبكة تواصل الإخبارية](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1kOE0zRXJQdzczMTlCZW4xYWlQUV9ObGFRelJLbFZoMTdxbVVwWXdtQlhOSTNiS0RoNDR5ZzBLZDk2NVotdmg0ZDhZbXFkc2Q3WnNR?oc=5) |
| 2026-12-14 | Instagram | Social & streaming | 137 |  | [조선일보](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPeTR5NEltTTdyV2xhZHgxVjBWWG1CSFlRRm9WN09TQXl1VG5yUkhBQ01GWF92Zm1vdHhlOC1lNUdfX0xjRno2RE1YQlc1Y0NWV3VteDRxVHpLRF9LQmpNejgtZDBqWnlxTlE0MzNyNEFOcnJWVjYzaEFUUl9EN19jd2k1OFVPSzNQ?oc=5) · [شبكة تواصل الإخبارية](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1kOE0zRXJQdzczMTlCZW4xYWlQUV9ObGFRelJLbFZoMTdxbVVwWXdtQlhOSTNiS0RoNDR5ZzBLZDk2NVotdmg0ZDhZbXFkc2Q3WnNR?oc=5) · [شبكة تواصل الإخبارية](https://news.google.com/rss/articles/CBMiU0FVX3lxTE0tSE13VFlPekdNdjVieS1TeHQ3R2ZXRllFblRoSDlURERVWW1FamlSN3FSVWZjX3JxVmVmSnFFVzc5Nnh4VWl3NnVHal9KQlBZYTJN?oc=5) |
| 2026-12-14 | WhatsApp | Social & streaming | 128 | 11,000 | [조선일보](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPeTR5NEltTTdyV2xhZHgxVjBWWG1CSFlRRm9WN09TQXl1VG5yUkhBQ01GWF92Zm1vdHhlOC1lNUdfX0xjRno2RE1YQlc1Y0NWV3VteDRxVHpLRF9LQmpNejgtZDBqWnlxTlE0MzNyNEFOcnJWVjYzaEFUUl9EN19jd2k1OFVPSzNQ?oc=5) · [شبكة تواصل الإخبارية](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1kOE0zRXJQdzczMTlCZW4xYWlQUV9ObGFRelJLbFZoMTdxbVVwWXdtQlhOSTNiS0RoNDR5ZzBLZDk2NVotdmg0ZDhZbXFkc2Q3WnNR?oc=5) · [شبكة تواصل الإخبارية](https://news.google.com/rss/articles/CBMiU0FVX3lxTE0tSE13VFlPekdNdjVieS1TeHQ3R2ZXRllFblRoSDlURERVWW1FamlSN3FSVWZjX3JxVmVmSnFFVzc5Nnh4VWl3NnVHal9KQlBZYTJN?oc=5) |
| 2026-12-13 – 2026-12-14 | Microsoft Azure | Cloud & infrastructure | 45 |  | [FourWeekMBA](https://news.google.com/rss/articles/CBMijAFBVV95cUxQRHZ1NldWQ2hDYXJtUGN3QS1HWU5HSUFiRkQ0SWx3cE14NmxwcHhZNTUtTm5HUlpnYk5lc2ZseG0yZ1AxWmZ3RmkyN2VHVlZvTHBNQ3A3Y24xb3R0aDJ5U0RNSzU3dFVJQ29lUzRvVjBSRElDVnRiSEQ5Q0tVX1hueEQ1bVlDSnh6QmptSw?oc=5) · [CyberSecurityNews](https://news.google.com/rss/articles/CBMidEFVX3lxTE5qcENDSFBndndRYTNDTDkyeTNPWUd4MEZlRkJSMzNJNWpMQ1FWRTU1VmZteWQ0dTlyUmU2SmkyVDVXU2hVTWsyWURIaDQ3YW1mOGlyZnlDRE9DTkRGRG9EZGcxSjBwNFpRMW81OEJtZDBnUWZh0gF0QVVfeXFMTmpwQ0NIUGd2d1FhM0NMOTJ5M09ZR3gwRmVGQlIzM0k1akxDUVZFNTVWZm15ZDR1OXJSZTZKaTJUNVdTaFVNazJZREhoNDdhbWY4aXJmeUNET0NOREZEb0RkZzFKMHA0WlExbzU4Qm1kMGdRZmE?oc=5) · [news.lavx.hu](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOa0ZkbDR1eVFLN2ZWeDZTYWp3bkhyOTdzc3hNOF9kdEhEU0dyVC1Hd2hFX3dmZHd2TU9nTWphQlJoRGpSRVhUWHhfc2txZGNXX2FqSktMYlZvUzFkNGpKM0dIRGk1Z3pEQmpnUElsX1BQUTZzUjctNXEtVWNWZkJaWldRWjNzOEs3RXh1NUpJSWtxSDJJNTFiVmRGT3R6Nm9jWWdLZkhYbzA?oc=5) |
| 2026-12-08 – 2026-12-10 | ChatGPT | AI services | 33 (status page) |  | [status.openai.com](https://status.openai.com//incidents/01M9A77Y1ESXC8R0B0SV7Q3M8F) · [Digital Boom](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9Pd3dsdUNxV0UyWjU3NzFOX3REOUpkNG5idXBBTTNqQmlOUjhyaG9ORmQ2M2wxd3FiMFVST2UzWUNiZTlpUEJ0RTRiRVpwS2VjYnB6LTVjSEpPRktQ?oc=5) · [深潮TechFlow](https://news.google.com/rss/articles/CBMiggFBVV95cUxOV0ZOdGIyejhPVkVCZmczRGdTclVvMGtHZTVScmJfT1hwLVRpcEdGMGNiZE9Td0VDZW9DUTRESTc0TjljVTNoa2lBaVJXODZQaHV5Z01uZklOODRMMzRrZ2Q2ZmZPdC1OQ3FlMFFzN2xUTnhxMUdCd0RYRXRZY0JjMHNR?oc=5) |
| 2026-12-09 – 2026-12-10 | Cloudflare | Cloud & infrastructure | 32 | 2,000 | [재경일보](https://news.google.com/rss/articles/CBMiYkFVX3lxTFBrUTA1cTJuZFRGa0hDa09SbHBvaGs5WUIxcWs1V0FsZXZxWTZfa2RoVzdxbjJfTTNNRDdWclNtYmZKQ3pxYm9Xdmo0cUU1THQwY0xKTjNVLXJOVlcyVG1vTW13?oc=5) · [www.tokenpost.com](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5vcHExRUxoQW5oa1AwSXByZXM4LTdMR0JEV1czUkl2Ym14S1hZaTdiUFlsd1Myb0x3YkJFNmZlMmQwVlZtS0hYNTYxLVdqN29IeUh6OTQ3LWpKdjQ?oc=5) · [Yahoo Finance](https://news.google.com/rss/articles/CBMipwFBVV95cUxNMkFqRDNMcmF4NFVZa1Z5bTRwTThqRUZxWnpfVEFWNlpiTjRyY0dNNFdDNW5GZW9rMi12TFhBcmVtZ0NOLUZ5eWs3ZVdlNXd4RnJxWVRIVGNRTV9Ga1BLYmVXR2lPUjBqRi0zdlFXcFdyMGNOUkVTWFhTdGtaWE16aTBsRDlWcEdtMmFFTVFMVk9KV084RHRXNXdyR2tXVTJjWTVwZWxJRQ?oc=5) |
| 2026-12-11 – 2026-12-13 | Microsoft 365 | Cloud & infrastructure | 13 |  | [KuCoin](https://news.google.com/rss/articles/CBMioAFBVV95cUxNcTl6NThxUlBnSGxXZUVHVWRMV3JJcFJNbFVUOFBtVVhMT1Y2cG9XRHVlYzBDc3hiR0VRaElrX3RXMDFwMm03TGdWcnlSLWViQzFVVDlLS0NHMTZtNDdJNHRQLTA2ejZrOWVsWEp2RHlnNlc4NnM4SE9Ldm9CWnljd0VKdF9ON1gzc281OEF2WFFrbmVoMTNsVkpzdnQwa3l6?oc=5) · [cedarnews.net](https://news.google.com/rss/articles/CBMilAFBVV95cUxPX1BraEhEeERjcFBNV1pfNFJRWkw1Y3lQWWZmLTNuY1RTYmJwT3VyWU94WlE3Y0I5WWRBM1lVLW1rcmFJVDdZbnJycjhpbGtrY1BDU2RwTUlyMU9DbUVNVG9XWVBrd0IwV1R0Y3pvZ1RZQ1d1bFZMYTBEdkttQzRiZ2xxekhaSjFWYm82LUNhVEdPeUtv?oc=5) · [cedarnews.net](https://news.google.com/rss/articles/CBMiggFBVV95cUxNQ0VHcGhaLURqaGJ2LVZyUjVWdjlYWnkwZndOcnlxS0dIT1d3a3l6cnZzTFl4Q1dybDRNdEt3emxvbVI1UmozVzB5bXdER18xNUx4WVI1dDRXcEFEV0tSODhxR3lZWUQwZXlwaDZHWmR1aUJLSmdMOUZrYTNEMEhGVnZR?oc=5) |
| 2026-12-14 | Microsoft 365 | Cloud & infrastructure | 7 |  | [www.techtimes.co.uk](https://news.google.com/rss/articles/CBMiggFBVV95cUxQLTlYUE5WRElINUoza3BaTWdWT0h5anc2RnE0OEk2cUZENUl1X1J1ZmNySEZEQXRGcWQ0UDVqY3IwS2ktYndKRzViQkFMVmNxRHZFeGJJSUtTYU5lLU5WU1ZBY3VtOUVGd2R2MkMyS2xYUDJUMWt0RVMzWjJ6VEJ2WENB?oc=5) · [infoq.com](https://news.google.com/rss/articles/CBMicEFVX3lxTE1fd1U4T29oeFJJeS02dE1La3ZKSFB0cTAtYXhOeXB0OWxjWjNRb2Vack9aZHJVWTQ4X2w3cjM2Y1pSOWlsTFJIaUNkcDNSaGY1VnliZlZuUkxXNmRoRTh2dG85dTY2X0VULXYzTE43Nnk?oc=5) · [Zee Business](https://news.google.com/rss/articles/CBMizAFBVV95cUxNVzdJU0hERC02bkJoTkMzcXZ2Y25KNU5ZcXMzdWwteDk4Z3F1SGk3NjdYY3A3MkJlYzNOaHBoaTVncTFxSms2ZHVJeUxjWVJKVGFhYWFBcUYxTDE4OE16QTB6ZTNrdTFjWkgwdUQzVUt3dUY3Y19pNG11Z3dLS2NkWlFuOUlOLU5rLWdUbTZ5ejg1SWRyQnBiUWU3TTl2Y2pNZklMS1VWYzlpUExyd09WM0VxSk9yeFkwQUdES3FkUG5IU2ZJbEgzbXJuMnM?oc=5) |
| 2026-12-08 – 2026-12-10 | Microsoft 365 | Cloud & infrastructure | 6 |  | [Yahoo! Finance Canada](https://news.google.com/rss/articles/CBMikgFBVV95cUxOemhka2JXdjZITnhWcUhFZGlxRkxHcHV1RllYaHNNSzVZSERHNjNIRk1nU0d3dUtQOUpjai1QVTVxS2Viekpsbl9MNVFNZE51R3EyT0FWSVpjMTgtQ3BXYXZ1NGFWQi1rSGd1MW5sdUlmMHVEYVZqMy1FZml4cTQwTjFxb0ZMbVY4WHBjaEtRUU5RZw?oc=5) · [Mashable SEA](https://news.google.com/rss/articles/CBMirgFBVV95cUxPdlc3ZWFTZExXZXBKcEw3OFVZZmpUQ0FwajJiVVVRZVlWczhQTHo1Zk1rSzlXeGlnSl9KSE1lUzhtNDVIblFOY3llUGU4WmNETndWaFlpd3BZZFg3QkdsbV8tSGtCcDJYYXkwcHF2NHVUY3ctSmZwSkxXOU9zcGhtb28zcU5sQjYzVmNlYTYyaEd5cVJSU2xEV05KSlFpQW5BZGxBQXZ5bGpPRUR1amc?oc=5) · [USA Today](https://news.google.com/rss/articles/CBMihgJBVV95cUxNWnYtZEtGbUVUZWxIUjlmQS1FMmFXdS1NMnlWc3JtNlZ2UXdUZ0tFUzJtbmFROU1iUUhDUk0zUE1LOW5iTXVJUEYtT3V5emJPdGRYNGMtaXdXNjlNNElpa1RVMk9sUFJodTJ2azA5Y0hVbW00ZHM4ZWpiNHJOQzJzMEYwZFF1QTBKMEtBeDFLd05zWDVpdE1wc3BWNFBwallzYUNoSmhERkd1UEZMNkZTOGtEVUFodGNoQmNPVmd5VmRYU0Q2WnVDRWw2MmY4bHdjdTNkeFc1OFN1SmpYOFJBbGkzTWhJRVVBM0hFVEYxTWRIejA1b0JudzQzeEl2aHhkUlItaGZB?oc=5) |
| 2026-12-14 | T-Mobile | Cell & ISP | 5 |  | [The Sunday Guardian](https://news.google.com/rss/articles/CBMinAJBVV95cUxNc1N0a0FPdWYyVnpQWmNDallNZDNQeldZbmlpeTZ2MXFrUzNqdExGRDRjWVByblBfQTcwTWFLV09laWNOZDlJY1lObDlFSGhxaVpHZGhvRXJRUkhMU1FEWjllVGJYNVZSNlBVczZlbklVUFhvcTA5S0JueHdlNHh3S1hhMnVTX0VPa3p2MlJjZVAwX0tRYkZrOVctM1FwbEU3SmM4b1pPYXBoTmNuZkZtenlKNW5WaWhjZHZoc2M3UWViRUVuYmVVcUt1R2Nyd0JlZ2xhVzNRTWpuV01xQ05ZZGtXVnhLRnVrSERCMjVraklDWU93cDlEQmpwRFMxbFNVWEh0SUxwYUhIdE1aVGl4Y0RJZmpzRzhoazJnUtIBogJBVV95cUxNRzIxRU9OMlc3QnZlUm1OWFVhcDlaQ2dGVXZnbTBkZ054MW9rajcwRzJac3BWUXB5eS02SG9UeXJhcmx6X2ZrZkZ0RGc3SVR5ajVyTFdlYm5VTjRfQTNnd1UyaEt1TWVPN3RIUE5YcGFZMV8xdEtQOEpxdXpOUndXTGVYSmdyYTRQLWEwN1d4SmhfQzNRZFlsVmpzT015U01UT3ZSUUpnM0JNTDZkTUNUcGF6dTdLVjZrTll2RXBrc19rX1c2ckxmQkZPV0tzbmM2ZndIMm1mZzI0QWhwQ1BHUU1BWUs2N193Um9vbURTcFI0VVJ4TXdWcmtrWUFFajdCRlJmSEozUldNMThFMEVYaFFiMDVhYXZZcmE0NzF2RlE2QQ?oc=5) · [The Sunday Guardian](https://news.google.com/rss/articles/CBMiogJBVV95cUxNRzIxRU9OMlc3QnZlUm1OWFVhcDlaQ2dGVXZnbTBkZ054MW9rajcwRzJac3BWUXB5eS02SG9UeXJhcmx6X2ZrZkZ0RGc3SVR5ajVyTFdlYm5VTjRfQTNnd1UyaEt1TWVPN3RIUE5YcGFZMV8xdEtQOEpxdXpOUndXTGVYSmdyYTRQLWEwN1d4SmhfQzNRZFlsVmpzT015U01UT3ZSUUpnM0JNTDZkTUNUcGF6dTdLVjZrTll2RXBrc19rX1c2ckxmQkZPV0tzbmM2ZndIMm1mZzI0QWhwQ1BHUU1BWUs2N193Um9vbURTcFI0VVJ4TXdWcmtrWUFFajdCRlJmSEozUldNMThFMEVYaFFiMDVhYXZZcmE0NzF2RlE2QdIBogJBVV95cUxNRzIxRU9OMlc3QnZlUm1OWFVhcDlaQ2dGVXZnbTBkZ054MW9rajcwRzJac3BWUXB5eS02SG9UeXJhcmx6X2ZrZkZ0RGc3SVR5ajVyTFdlYm5VTjRfQTNnd1UyaEt1TWVPN3RIUE5YcGFZMV8xdEtQOEpxdXpOUndXTGVYSmdyYTRQLWEwN1d4SmhfQzNRZFlsVmpzT015U01UT3ZSUUpnM0JNTDZkTUNUcGF6dTdLVjZrTll2RXBrc19rX1c2ckxmQkZPV0tzbmM2ZndIMm1mZzI0QWhwQ1BHUU1BWUs2N193Um9vbURTcFI0VVJ4TXdWcmtrWUFFajdCRlJmSEozUldNMThFMEVYaFFiMDVhYXZZcmE0NzF2RlE2QQ?oc=5) · [PhoneArena](https://news.google.com/rss/articles/CBMijwFBVV95cUxPZzBxYXNfbUhEeDNwalNmaDVmSmo1MkkwcF9kekhKblNQVDRxRDdhTFpKUG1nTWRYb2dVZFl4eEluWVh1czhLa3FrZmg4cFdBZVljU09OMFh6dVE5SlhxN3lhTzNuY2ViTngzT29hMVNMQWJkLXlOSV9abU1ua2RHcmF5YjdhWVR5cXVxRmtjaw?oc=5) |
| 2026-12-07 – 2026-12-09 | AT&T | Cell & ISP | 5 |  | [wdtimes.com](https://news.google.com/rss/articles/CBMi-gFBVV95cUxNc25GVkE3TUFVTklzdERXdjdmNndtSGw2UkRnMklLOGlBdGl4Vk9MUjZIV3VUbVRHbGp5d1dIS1F2V3ZxUGI3YVpxNEFCYVRmcEdLa1hXaVdwN09BTXpRMjNJWWQ5bHRSSWVUTkZua3RUTUs1blZZU0FXaTBtQWdPQTVJYmVLXzM4MDdiNzVGcXZmMk5HX0FpQXpVeVlBdGFHdGhkaUpiaXk1d3BocDE2QmlrSnI1cjNOamFQbEdlVElhdzVHc3kyZzVzekR2a2FtZVdIa2h4dUowUWVDNUM3X3JSb0ZnMGxXX1pEbjJLUVNaUU5BajFhekVR?oc=5) · [shattered.io](https://news.google.com/rss/articles/CBMikAFBVV95cUxNdmpMX016YUxBa0ZfdDUwOVhZbG5ZWHhQOHJ5RHZCUHRXSDRjeS1USjdlUHFHLW9USVBQOFpZMmxxZlkyc3NVRHVLTTlSSGZOWUZVZHVCRmRHREZhU01xVmZaYTJjTlVva2RaSUoxSlhPbWt0d0sySUV6a2NqYnJ3WjlYUVlYMVZHSnJjd19yV3g?oc=5) · [TradingKey](https://news.google.com/rss/articles/CBMihwFBVV95cUxOX2tqTFQ4S2t2cWh1c015NzE5LVBjYWprTzhjZFJxekZycHVMQWZVY2xfVTJPZHpXQnBkbjBEWExHU0YxcEFiZmM3Z1hab0s1cnRmd1hxOUZqVUJnbHFaNXZFODF6RWwwb0hBbDZpeEdVVkJ5SGVhazlHeGcwLVRRSzFzOGZXQWM?oc=5) |
| 2026-12-11 – 2026-12-13 | ChatGPT | AI services | 5 (status page) |  | [status.openai.com](https://status.openai.com//incidents/01M9JGQ2Q4W0YCBJ9Y7MK83G1A) · [status.openai.com](https://status.openai.com//incidents/01M9HNXJMJS7GX6CTBV93TCCWH) · [TechGig](https://news.google.com/rss/articles/CBMirAFBVV95cUxPUW9IQlE1ZElWZXJSU3VHeWs2Mjk0V1VXUTAybTZHcEwwM052bUR3OTZ6dnBEWHpZU1ROVU4tX1FqdWtXZ0xWdHdvcjFHaTByeTFkbzVvUm5Wdm0tWk5KT2xlelNPYVFDVTNzWkZIN3l6TWdMcVVDVEd3MTRqdFZSTG1MMldUMnBMNmZzeXlrbnNYcVNlc1ZOZ2dtdGpGSDQ0VzNhbUktWGJrR2ZU0gGyAUFVX3lxTE8wS1FBU00yVkUwcTNDb0lkdnNzRFNPNDhnTlhua1hjQmVBbXVSQmVOV05vN0d3dVNMeVNEc2FzNGVWdkRsZEpWdTFxclQ0X1Fwclk0LW9LNjhIWVpKcHhYU2tscFZLVzJSY0ozNnZ0VUljMzEwOVhJeFZzeHk5b2JqdUdsYlpXSjdPcnNGazYzRTJ3TlJ0d2VOaktIMzZxTzVaRlZ6OXp6VjY2VjRCRnlIekE?oc=5) |
| 2026-12-12 – 2026-12-14 | AT&T | Cell & ISP | 3 |  | [ad-hoc-news.de](https://news.google.com/rss/articles/CBMi0AFBVV95cUxOb2wtWHlwSExpWEJFbXd1VTMzbHdfMjA5TEJIUlk0NUFCTU95Z3pNdkNZYUlfcURCMThEamNDZjgzUm01TEdRR1VaeEQ1Q3ZxNlUtLWRpdDFJdkJEeGlHeDRvTkdaN05TUENOdG1WS3BpRDFBYnN0WFFTZDhrS2hqVDB0b0NRVU5ta1Rla24xbkdsYlFWRzU2N2lWdXk2bk4yRHVBbVdKdXBXRFpqVHdQS2RGdkt3U2dnTk13WGtiRTdyUTZjMzBiY0kyMW9WNGwy?oc=5) · [TIKR.com](https://news.google.com/rss/articles/CBMimAFBVV95cUxOWWJoT3NJMjBoN1U1Y1cwTVVpSFVzTDk1dzdwbGljaEZWaXluTjJMNXU5SDgzQUlTZjQwdERqU3VFSXpSNVhjTTFIUUNvRThacEF5ZVN4S2JrdFhVaVJNaVRJaHV5ZzhqR08wbUZpVE5oY1BNNFdaVnFMNlljVFlmU21pUDZsMjM0UHJsdDNtenpzMXliYWw1Rw?oc=5) · [PhoneArena](https://news.google.com/rss/articles/CBMijwFBVV95cUxPZzBxYXNfbUhEeDNwalNmaDVmSmo1MkkwcF9kekhKblNQVDRxRDdhTFpKUG1nTWRYb2dVZFl4eEluWVh1czhLa3FrZmg4cFdBZVljU09OMFh6dVE5SlhxN3lhTzNuY2ViTngzT29hMVNMQWJkLXlOSV9abU1ua2RHcmF5YjdhWVR5cXVxRmtjaw?oc=5) |
| 2026-12-14 | X (Twitter) | Social & streaming | 2 |  | [Livemint](https://news.google.com/rss/articles/CBMi8AFBVV95cUxNclNVVFJ1Z3FfNkowWWNPOFpxVXdHdEVldWtyV0VoZi1uR0RWWVp6YVNLY255UHUxeUlFSUFod1pSSkE4eWRtTXExcjFGbzNsN2hiYmdqb3k0NkRjQjVUQ19rYTQxSkNQM2ZwRU81TnBpN0dHclRiNXZjNndUZk90VVFUVHMtUUJBd1VtN1l1YWFCaEVvMWc0aHpHbDFQYkRPdDRjMHNZTUthNUg4cHNhUWJLQWQxX3pGVE5UeDlybjJvaGFJbnhuaXluTjRCN3gxa1ZCb084MDFLaXdnQzNGTU5BRExHam51VG51YWNFOVbSAfYBQVVfeXFMTW9pczEwN1c5ZEhkaGNZSjRBd3lycU8yZk94TWtEZHFOWjlod1B0aVJkZ1o5ZDFCLVhodTd4OERmMWRRdGpDb1VlZGVpQ2FkT01vTlNJekx0dTRMTnhiUE5tdmNwSWlmc2VQUFNmSnA1UG9ULURxWEZidmlHTk50MFUta1lDb3ZrZ1hJdjJlWVJzX29fNFZMNHdUUXFwcnNhMjU1M1RlUS14a2RuOG1XSDFYN3VSbFh5MmJSUWtwMjUtVGtZS2VjZEZlWFJYbFE4S0YzZEZTM19MSy1FZ01rYW9jbVNsdjVpX1AzYjV6ZU0tWTVESEF3?oc=5) · [Howl.Link](https://news.google.com/rss/articles/CBMiO0FVX3lxTE9CUG9aQXF6aWI3V1p3M1g3eW9zektsZFZsbWx1eFBfSmF2b1NiVEdXbkN5eHlqR2R0MFBr?oc=5) |
| 2026-12-14 | Verizon | Cell & ISP | 2 |  | [RG.org](https://news.google.com/rss/articles/CBMifkFVX3lxTFBXX3dxeVRfSVAxNnh5cDZzU1Bmek1hQkFaVWVRbW9DV25JZVByQU8tUVo5cWl3UFBjVnR4cDJXTVlIaFJyMkJpZ2RoM3FBNkJLS2NrX3REVWJySFp3cXdLbmY5NnJ0S1RYcjJQR1JDQkF3TXhxYkVpU0FQcE0tQQ?oc=5) · [PhoneArena](https://news.google.com/rss/articles/CBMijwFBVV95cUxPZzBxYXNfbUhEeDNwalNmaDVmSmo1MkkwcF9kekhKblNQVDRxRDdhTFpKUG1nTWRYb2dVZFl4eEluWVh1czhLa3FrZmg4cFdBZVljU09OMFh6dVE5SlhxN3lhTzNuY2ViTngzT29hMVNMQWJkLXlOSV9abU1ua2RHcmF5YjdhWVR5cXVxRmtjaw?oc=5) |
| 2026-12-09 – 2026-12-10 | Facebook | Social & streaming | 2 |  | [FoneArena.com](https://news.google.com/rss/articles/CBMiogFBVV95cUxNMm1OY2NmQ3JyNlRBQmlyT2lybE1GbktXQjZpVWNYUU1BMmttLXlnY2psS1oyb1JzazdmaUpyRTJheExCZC0wV05vRzV2dkY1QkoyRlVRUFJxVEhmY19ucm5pZ1MtcVZKaHUtYmk1cl9RZGxfbi1sUXotQURVWWZVbWlEN19lWk1xQnBORW5ydU9zNW1QQ1ctQXE5Z294d1l2Y3fSAacBQVVfeXFMTVNzYmotVHEyaHBnR3F4c2hnWUwycjREdE9wSWdKREh1SWRIYzdUQTkzTXowOEl1Z3J1Nm1ILXdjV3FBQmxHVGZoazlpREhueWg5QThOMXZSelhRN2tHTlpWY004V29mRGE2WXdTeHRTUVlUb1RtRm5UQlBnMVBycEE1cU13VXAwbllDY1ZOaWRsVHNzYXNuT0llUm9aaWNSZ2w3aTVPeFU?oc=5) · [Howl.Link](https://news.google.com/rss/articles/CBMiO0FVX3lxTE5QTGRINkNPZzBlWmNZZGhCZjYzdFo5SXluUmo5aUV1WVQ1V29wMmRwNVNuMnRReWltM0Vj?oc=5) |
| 2026-12-13 – 2026-12-14 | Cloudflare | Cloud & infrastructure | 2 |  | [Pluang](https://news.google.com/rss/articles/CBMihwFBVV95cUxQSEN2Y1pwaGdkVXBCamMwVHFUeHhQMUFTNEVEZzhmNTN1OEtLcUxmTTQ5eEpZOXBjdmtubmFzLUFhZzhaeE1JVHBCQkp3bXFXLVRuckJLRUFtYm9KdGpTVmgzOHU2cDBjS1YzWEQ2WWFpcFhXakNvdV9UVHItUzVYbkg4VVNES1E?oc=5) · [TradingView](https://news.google.com/rss/articles/CBMi1wFBVV95cUxNeERVNFFYWGVpeHhjb1Zoc0tfcU1sQkVFQ2k2U2ZRbW5QN2luRDY4Z0FtMHVMbWRvcXBZRjlyOUg5eEZWX0JocTFHVUo4ckxWcU5nLUVkX19XME1seklVMXpIT3k0MFUxMnNhTTVBc2g5WlVaOXFIWkl6THRUOWVhOGdJYXRYVUxsbjZkOTVRNUF3RXZXdWM0RjdsdXJGSHp2aklmcmItSTdQb2tiUDFyQlpocGhBM01FZWg1dVhRcDc1M0ZJYzZqTklUMVUyZkRpZW5odDk1aw?oc=5) |
| 2026-12-07 | Chase | Banking | 2 |  | [TipRanks](https://news.google.com/rss/articles/CBMi2AFBVV95cUxPb250MmVfR1k0V2loVjkzN3RWNm1lUGx6UmJaUGtLZ1dCdjVhd1Rya3ZndkxTMmV3OHM2dGJLR245MGxJNVE4YlkzNERlV3VfM21pZUM1T21BcEI1YndvZzJEZXIydkVQazFaWUhUYkp2cXFad1gzVk9LTm0zY2pDY1BCTUpCbkxPaDZlMXA0OXpTa0dUVHNPMGdodWd5ZldPQ1Jta0NzNDI5OG9yeWhLWkk2bjBxZW1PeWMtNW9PU0FLUEZzc2djRmlrTUM2Y0ZLLUNnYmtVQUY?oc=5) · [Business Model Analyst](https://news.google.com/rss/articles/CBMiekFVX3lxTE5KbzMyMGJnSkcyQlZ6Z0FTTTJUZlJwUjRuX0huQ3c3VGVVcGRtMWdhbzhhUml5c0l0ZkFUN2xJN3VGaEtwZnk1cGxmd29YVnVRUEw5dFdKOTRaazI5aWxaZEFOT1J1ZnZnNlZjYlI1bmhaVndUYmdVR1Rn?oc=5) |
| 2026-12-09 – 2026-12-11 | Claude | AI services | 1 (status page) |  | [status.claude.com](https://status.claude.com/incidents/9hy5kp9hjyd2) · [status.claude.com](https://status.claude.com/incidents/ny2cxjf1b0hr) |

## Single-source mentions (5)
Often minor or local. Check before adding.

| Dates | Service | Industry | Sources | Reports cited | Top links |
|---|---|---|---|---|---|
| 2026-12-10 | T-Mobile | Cell & ISP | 1 |  | [24/7 Wall St.](https://news.google.com/rss/articles/CBMigAJBVV95cUxOd1JLNXBLVUFMZUVERVJNNUpSc3hFeTUzX1kzQUZ6SXNYdDdkOXR3ODJXNEgyeGNVdk5qMjRjOXUwcV92TmRpbXY2bkJuRFVuSFJLR0FUcG9wUFZsUV90NHNVcXdRUEl6UWlEa1VoQmhqUU5ycm1YRmxDYzhkTk1RanlDLUg1bVRmUkV2UmFZYk5kVGtBRmpMNTRaTVFTVHY2YklMbFdXMUo1RHE5cXVVZGd6bG00bHlsV29ZYWQtcW9kbXk5NlRidWtUS1Z5WkpQdXBfZmY5dU1VemhMTUVhMVN3UmMybjQ5Q18zeGNEYmd4ODFkR1hTSUl3bWVNU0lE?oc=5) |
| 2026-12-13 | Zelle | Banking | 1 |  | [Digital Boom](https://news.google.com/rss/articles/CBMiWkFVX3lxTFB0QTF2VXlpX3JDZ0Z2WjRRWjNWeFp0VjQzLTI4TFpvWC1oNlgwMFh2MDJzUHVfMGxnazhoY0Z1R1Zod21KYUtBQ1BPVFl4MWN5ZnBCN1J2WXNydw?oc=5) |
| 2026-12-09 | YouTube | Social & streaming | 1 |  | [FoneArena.com](https://news.google.com/rss/articles/CBMiogFBVV95cUxNMm1OY2NmQ3JyNlRBQmlyT2lybE1GbktXQjZpVWNYUU1BMmttLXlnY2psS1oyb1JzazdmaUpyRTJheExCZC0wV05vRzV2dkY1QkoyRlVRUFJxVEhmY19ucm5pZ1MtcVZKaHUtYmk1cl9RZGxfbi1sUXotQURVWWZVbWlEN19lWk1xQnBORW5ydU9zNW1QQ1ctQXE5Z294d1l2Y3fSAacBQVVfeXFMTVNzYmotVHEyaHBnR3F4c2hnWUwycjREdE9wSWdKREh1SWRIYzdUQTkzTXowOEl1Z3J1Nm1ILXdjV3FBQmxHVGZoazlpREhueWg5QThOMXZSelhRN2tHTlpWY004V29mRGE2WXdTeHRTUVlUb1RtRm5UQlBnMVBycEE1cU13VXAwbllDY1ZOaWRsVHNzYXNuT0llUm9aaWNSZ2w3aTVPeFU?oc=5) |
| 2026-12-12 | YouTube | Social & streaming | 1 |  | [ETV Bharat](https://news.google.com/rss/articles/CBMi0gJBVV95cUxNRlFQR3dETm1haFZuaWpHdFdSOVN6QkpIZW5YOXVFQWdXdnJrVHJnU3dzT19Oc01YYnBVOWNtZFR5OFgtS25oeG0xVFowMzBsVGtCQlJlM1AxSGtxVU9falVGVTA5SV9taXpibHBiNWhvcXNKQlhHZEUxbHcycGhhV3J1TEVJeDRSN2lYek1OTk53dHFRcU1nMy03LVJfTUFCWUc1T1Rsbk5xZkFoamhpZlUyem9GWUlFcnlPOFo2TTdkQVpJUlY0amg5ZndMNXJabmppVDRHbVlQRTdMVDZTejRFQnZ6a3ZzS1BWSVIxcGVPeUtjZ0otUV9CWkR2MDBGdEY4amc0UzA5b0ZkQjdOLURUS2NBaVFXNERUS0hyMGZ0STl2UkUtODBNMF93akxmZDlTTHR6eVhwYWhBTGdPX0ltMVhvcmg5VE1Xa0c4VzBVQdIB1wJBVV95cUxOU1kxSW1uQThoR3ZTMjRTX0VIUEQ2eDJmMmpCc2FpcGNkYmltQmZMeS1Cd3p4Vk1ial82bjQ1X3ZCdHZ2MDBkemJPbGRHQ2dzLVg1SlNBVC1pbnF0SmJrYkdEZUdsY0t3bm85Smp0aVNRWWh0U1QzbWVsaUE2UmFhT3lQLWhQSHU1RWY2d0xkcmpyeDlNNHFkVUNqbzg4ZXJ1R0dRanppNUFMX0NwN09BQmZaMjJxM1AtVUJyVll4amdjR3dTM3JJSkZfNEJuTWVEWWtZNUZoM1ZWeHhOdHdmc1FOZ1p0RWdoWG5BRUdlLXZ1eEl1NW95VFRCalBhaFZ1cDJBbWstSm1lRHM1RW9MMG1INXJJOFMwLWpSR1ZnaUNvZDF0WmRRY2VwR1R2dlplYTcwd0pxRFRjRXdkbnJfRFZCVHlkeFRkSDBwZzN2M3RMak92UnVN?oc=5) |
| 2026-12-07 | Wells Fargo | Banking | 1 |  | [Business Model Analyst](https://news.google.com/rss/articles/CBMiekFVX3lxTE5KbzMyMGJnSkcyQlZ6Z0FTTTJUZlJwUjRuX0huQ3c3VGVVcGRtMWdhbzhhUml5c0l0ZkFUN2xJN3VGaEtwZnk1cGxmd29YVnVRUEw5dFdKOTRaazI5aWxaZEFOT1J1ZnZnNlZjYlI1bmhaVndUYmdVR1Rn?oc=5) |

## Sources that failed this run

- `https://api.gdeltproject.org/api/v2/doc/doc?query=downdetector+%28outage+OR+down%29+sourcelang%3Aenglish&mode=artlist&format=json&sort=datedesc&maxrecords=250&timespan=7d -> HTTP Error 429: Too Many R`
