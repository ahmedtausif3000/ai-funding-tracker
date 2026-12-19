# Run 2026-12-19
- Feed health: 27 feeds, 21 returned 200; 5 Google News feeds returned 429 (gnews-4, g1, g2, g4, g8), techfundingnews 403, citybiz 0 items. 790 raw items, 134 prefiltered, 15 groups selected.
- Counts: 17 candidates, 21 rows extracted, 9 inserted (1 in view), 12 merged into existing rounds, 361 in view / 2154 total.
- In-scope rounds added:
  - Databricks: $4B, unspecified round (late stage), led by TPG, Clearlake, J.P. Morgan Asset Management, T. Rowe Price
- Merged into existing records (already tracked): Physical Intelligence $1.5B, Ramp $3B, Cyera $1B Series H, ClickHouse $500M Series E, Ellipsis Health $70M Series B, Aurascape $55M Series B, Goodfire $200M Series C, plus out-of-AI-scope Antares, Teamworks, SHINE, Airfield Bio.
- Suspicious: Starship $56M item is a stale Jan 2022 story (row dropped). Ramp and Cyera is_ai_ml set true on weak evidence (conf 0.6-0.65). Crunchbase roundup text was truncated, so item 10 was not extracted. Ellipsis and Aurascape details came from web search because publisher pages were blocked (403).
