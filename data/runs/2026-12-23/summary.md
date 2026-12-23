# Run 2026-12-23
- Feed health: 26 of 27 feeds returned HTTP 200; 1 did not (see candidates.json stats).
- Counts: 25 groups; 21 rows extracted; 17 inserted, 4 merged into existing rounds; 364 rounds in view (2278 total).
- In-scope rounds added: none. All 17 inserted rows were excluded (non-US, debt/grants, public companies, or below $15M).
- Notable out-of-scope: Halter (NZ, Series F, US$255M), Quantum Systems (DE, Series D extension, $11B valuation), Pickle (KR, $73M).
- Tractian: QIA joined the Oct 2026 $130M Series D (add-on, amount undisclosed); marked duplicate.
- Suspicious/skipped: Utah Business year-end roundup (no announcement dates, likely already stored) and the other ANZ rows in the Startup Daily roundup were not extracted. Several blocked-403 groups (Unbox Robotics, Einride) were left without lookups since non-US or under the amount threshold.
