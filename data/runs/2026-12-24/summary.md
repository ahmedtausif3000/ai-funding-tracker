# Run 2026-12-24
- Feed health: most feeds returned 200 (gnews, prnewswire, alleywatch, crunchbase-news); at least one feed returned 403 with 0 items. 908 raw items, 94 prefiltered, 63 groups, 24 selected, 27 candidates, 15 article texts fetched. Google was not rate-limited.
- Counts: 27 candidates, 24 rows extracted, 18 inserted, 6 merged into existing rounds, 365 rounds in view.
- In-scope rounds added: none. Of the 18 inserts, all 18 were excluded on insert, i.e. out of scope.
- Pickle ($73M Series A, SF, AI agent, Altos Ventures) was already stored from an earlier run, so it merged rather than inserted.
- Blue Origin $10B Series A (Dec 7, led by Coatue; Bezos co-led): US but not AI, so out of scope.
- Suspicious: Outmarket's "$50M" headline looks like cumulative funding (Series B of $34.5M was Sept), and Miter's $40M Series B dates from Sept. Both kept as exclude_reason=duplicate.
- Kintai €250M facility could not be verified via search; kept as an excluded row.
- Mistral €3B Series D came from a roundup headline only; kept as an excluded row.
