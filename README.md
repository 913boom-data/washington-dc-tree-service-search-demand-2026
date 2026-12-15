# Washington DC Tree Service Search Demand 2026

Original data on how often people in the Washington, DC (Hagerstown, MD) metro (DMA) search for tree service, tree removal and stump grinding each month, and how often Google shows an AI Overview on those searches. Search volumes measured on 2026-11-23; AI Overview checks from 2026-11-23 to 2026-11-30. Published by [Hometown Tree Experts](https://hometowntreeexperts.com). Released under CC BY 4.0.

## Headline numbers

- 41 tree service search terms tracked (41 distinct searches), with 236,310 searches combined in 2025 (about 19,692 a month).
- Busiest month in 2025: April. Quietest: November.
- January to October 2026 vs the same months of 2025: 210,590 vs 203,440 searches (+3.5%).
- Most searched terms (average per month in 2025): tree service 2,783; tree removal near me 2,615; tree service near me 2,583; tree removal 1,667; arborist 1,575.
- Fastest growing terms (January to October, at least 100 searches in 2025): lot clearing +413.0%; tree service +79.7%; tree service rockville md +75.0%.
- Google showed an AI Overview on 20 of 20 tree service searches checked on 2026-11-30.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `washington-dc-tree-service-search-demand-monthly.csv` | 902 | Monthly searches per term, January 2025 to October 2026 |
| `washington-dc-tree-service-search-demand-summary.csv` | 41 | Per term: 2025 average, total and peak month, January to October change, and close variants |
| `washington-dc-tree-service-google-ai-overview-checks.csv` | 40 | Whether Google showed an AI Overview, per search, location and check date (2026-11-23, 2026-11-30) |

## How it was measured

- Search volumes: Google Ads Keyword Planner monthly search volume for the Washington, DC (Hagerstown, MD) metro (DMA), pulled through the DataForSEO API on 2026-11-23. Google rounds these volumes, so treat small numbers as estimates. Google reports close variants as one number (0 terms here, marked in `same_search_as`); those count once in the totals. Totals count searches, not people.
- AI Overview checks: live Google searches from the listed locations through the DataForSEO SERP API. Only complete check runs are included.
- No individual business other than the publisher is named. No prices are included.

## License

CC BY 4.0. Credit Hometown Tree Experts (https://hometowntreeexperts.com) when you use this data.

Last updated 2026-12-15.
