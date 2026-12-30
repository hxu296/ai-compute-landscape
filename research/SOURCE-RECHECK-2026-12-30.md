# December30 source review

## Equipment credit and project funding

The two reviewed analyses use [Oracle’s December15 10-Q](https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm), [Broadcom’s December16 10-K, p79](https://investors.broadcom.com/static-files/eb060c5e-fb54-4e4f-b7eb-635123acbd29), [Duos’s December23 release](https://ir.duostechnologies.com/sec-filings/all-sec-filings/content/0001079973-26-001664/ex99x1.htm) and [Axe’s December28 8-K](https://www.sec.gov/Archives/edgar/data/1446159/000117184326008281/f8k_122826.htm). Their publication dates, different balance dates and forward conditions remain explicit. Counterparty matching is an inference, not confirmation. Financing commitments and acquisition payables are not new hosting revenue or operating capacity. Supporting observations enter the evidence ledger without changing exposure scores, investment assumptions or company financial series.

## Refresh outcome

December29 scheduled run52610328656 explicitly refreshed research at20:46:32UTC. December30 manual run52763205232 completed successfully and explicitly refreshed research at13:48:55UTC with unchanged benchmark selections. The full logs were inspected. The demand update exactly matches the established December30 projection roll; current site/timeline snapshots and feed history are preserved.

The price endpoint returned HTTP502 in a bounded13:49UTC retry. Last-good prices remain alongside the visible source error; Compute Desk is healthy. The existing daily reminder retains the retry.

## Policy checks and correction

The [GovInfo record](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/s/BILLSTATUS-119s6088.xml), updated December28, still shows presentation on December21 without an enactment entry. No signature or unsigned enactment was confirmed. The [Federal Register query for BIS](https://www.federalregister.gov/api/v1/documents.json?conditions%5Bagencies%5D%5B%5D=industry-and-security-bureau&conditions%5Bpublication_date%5D%5Bgte%5D=2026-12-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-12-30&per_page=100) returns one December29 battery-investigation comment extension, not a section1758A(f) implementing rule. This corrects the prior report’s zero-result characterization for the December23–29 window; absence of a matching rule does not prove no government action occurred. The two milestones remain separate follow-ups.

The New York bill page again returned403. No enacted chapter-amendment text was confirmed, so the published distinction between posted law and announced negotiated terms remains. Neither legal milestone nor site-specific clearance is inferred from discovery coverage.


## Map refresh repair

The refreshed Epoch snapshot contains80 US sites, including Starbase. The existing geometry lacked that city marker. The generator now uses Starbase’s [Census ACS26 incorporated-place internal point](https://tigerweb.geo.census.gov/tigerwebmain/Files/acs26/tigerweb_acs26_incplace_tx.html), GEOID4870070, latitude25.9751956/longitude−97.1978052. This locates the city, not the facility parcel. All prior state paths and city coordinates are unchanged. The matching downloaded Epoch ZIP replaces the stale local validation cache; no snapshot rows or capacity assumptions were edited.
