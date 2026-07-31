# Website Traffic Analysis — Alfido Tech

Analysis of one week of traffic data (Aug 19–25, 2021), produced for the "Website Traffic
Analysis" project brief. Covers landing/exit pages, bounce rate, engagement funnel, user
flow, and geographic traffic origin, ending in five optimization recommendations for
Alfido Tech.

## Deliverables

| File | Description |
|---|---|
| `Website_Traffic_Analysis.ipynb` | Full notebook: data cleaning, metric definitions, all charts, and the underlying code |
| `Website_Traffic_Analysis_Report.docx` | Short-form written report: headline numbers, key insights, and action items |

## ⚠️ A note on the data

The brief asks for classic web-analytics metrics — **sessions, users, bounce rate,
average session duration, referral sources**. The dataset linked in the brief
([Kaggle: website-traffic-analysis](https://www.kaggle.com/datasets/bhanupratapbiswas/website-traffic-analysis))
is **not** a server/web log. It's a **music smart-link click-tracking export** (the kind
produced by services like Linkfire), with these columns:

| Column | Meaning |
|---|---|
| `event` | `pageview`, `click`, or `preview` |
| `date` | day of the event (no timestamp) |
| `country`, `city` | visitor geolocation |
| `artist`, `album`, `track`, `isrc` | the music release the link points to |
| `linkid` | the smart-link ID — the closest thing to a "page" |

There is **no user ID, session ID, timestamp, page URL, or referrer/UTM field**. Rather
than fabricating plausible-looking numbers for metrics the data can't support, this
analysis maps the brief onto the closest honest equivalents and flags every
approximation:

| Brief asks for | What we compute instead | Why |
|---|---|---|
| Landing / entry pages | Top `linkid` by pageviews | `linkid` is the actual "page" a visitor lands on |
| Sessions | Pageview count per `linkid` + `date` + `country` + `city` group | No session ID exists; best available proxy for a discrete visit |
| Users | Distinct `country` + `city` combinations (lower-bound proxy) | No user/visitor identifier exists |
| Bounce rate | Share of visit-groups with a pageview but no click/preview | Proxy for "landed and did nothing" |
| Avg. session duration | **Not computable** — no timestamps, only dates | Substituted with click-through rate and bounce rate |
| User flows | Sankey diagram of pageview → preview / click / no-action | Closest available visual for how traffic splits post-landing |
| Referral sources | Country / city distribution | No referrer or UTM field exists |
| Exit pages | Same links as entry pages, ranked by bounce rate | Each `linkid` is a one-page destination, not a multi-page journey |

## Headline numbers

| Metric | Value |
|---|---|
| Total pageviews (visits) | 142,015 |
| Users (proxy: distinct country+city, lower bound) | 12,393 |
| Total clicks | 55,732 |
| Total previews | 28,531 |
| Click-through rate | 39.2% |
| Preview rate | 20.1% |
| Bounce rate (proxy) | 44.7% |
| Average session duration | Not computable — no timestamps in source data |
| Unique entry/landing pages (links) | 3,839 |
| Unique tracks | 3,562 |
| Unique countries | 211 |

## Key insights

1. Traffic is heavily concentrated in a small number of links; the long tail gets little traffic and little individual optimization.
2. Most visitor loss happens between landing and converting — this is the biggest lever available.
3. Traffic volume and conversion rate don't move together by country — some lower-volume countries convert notably better.
4. Bounce rate varies a lot even among top-traffic pages, pointing to page-level issues, not just traffic-quality.
5. Visitors who preview but don't click are a distinct, warmer segment than a hard bounce.

## 5 recommended optimizations

1. Fix the highest-traffic, highest-bounce pages first.
2. Turn "previewers" into "clickers" with a clear CTA right after preview.
3. Shift promo effort toward higher-converting geographies, not just higher-traffic ones.
4. Standardize the layout of top-performing, low-bounce links and roll it out to the long tail.
5. Instrument what's missing — add a user/session ID and real timestamps to future tracking.

## Reproducing the analysis

```bash
pip install pandas numpy matplotlib jupyter nbformat nbclient --break-system-packages
jupyter nbconvert --to notebook --execute --inplace Website_Traffic_Analysis.ipynb
```

Requires `traffic.csv` (the raw dataset) in the same directory as the notebook.
