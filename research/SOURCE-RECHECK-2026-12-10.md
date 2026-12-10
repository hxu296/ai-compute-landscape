# December 10 source and publication review

This catch-up review began December 10 UTC. The archive retains its original editorial dates; no reviews are backdated to the intervening days.

## NVIDIA commitments and compliance

The [December 9 filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm), for October 25, separates maximum guarantees, conditional cloud commitments and export-compliance uncertainty. Guarantee subcategories remain nested; future capacity, accepted deployment and contingent payment triggers stay explicit. No fine amount, realized loss or new installed-fleet total is inferred.

The [November 23 governance filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000090/nvda-20261122.htm) supersedes the interim arrangement effective November 22. The earlier story retains its ID and November 16 date, with a December 10 update.

## Financing completion versus future funding

The [CoreWeave closing filing](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000490/crwv-20261207.htm) confirms net proceeds and a December 9 close. The [December 7 plan](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Advances-Financing-Strategy-to-Fund-Existing-Backlog-Through-2027/default.aspx) separately describes priced debt and expected prepayments. Those states remain distinct; the company’s parent-level financing assessment is not generalized to every asset or future project.

The [November 20 Anthropic closing announcement](https://www.anthropic.com/news/ipo-close) updates the November 11 proposal story in place, with the original date and a December 10 update. Gross issuer, secondary and placement amounts remain separate from net cash and compute spending.

## Research refresh recovery

The December 10 scheduled workflow appeared successful overall, but its log showed the research refresh failed because InferenceX result448725 lacked an independently checked topology. Older snapshots were retained. The [selected job](https://github.com/SemiAnalysisAI/InferenceX/actions/runs/46147871534/job/141127753951) matches result448725: eight TP2 prefill workers and one TP16 decode group, totaling32 physical GPUs. Per-worker records independently sum to32. The API observation date is December1; the new retrieval is December10. Output288744.66228tokens/s and logical input39588381.17406tokens/s are whole-group rates. Role-local rates are not substituted as all-GPU rates. The unknown-topology rejection remains; this verified run was added to its allowlist.

After that addition the refresh completed locally, preserving the four other selected result IDs. Capacity remains a workload-specific extrapolation, not a measured global token total or a matched-price claim. New Epoch projections remain estimates, not metered power or chip counts. Existing company financial scopes, quarterly exposure inputs and contract rankings are preserved.

The refreshed Epoch snapshot names St. Francisville, Louisiana and Abernathy, Texas. Their city locators were regenerated from the [Census 2024 Gazetteer](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2024_Gazetteer/2024_Gaz_place_national.zip) place internal points (GEOID 2267215 and 4800160 respectively); these locate cities, not exact data-center parcels. State paths and existing city points are unchanged. The existing map regression now covers both new cities; Toney retains its explicitly documented state-centre fallback.
