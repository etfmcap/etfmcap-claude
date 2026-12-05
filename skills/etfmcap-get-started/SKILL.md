---
name: etfmcap-get-started
description: Use ETFMCap to explore actively managed ETFs available in Europe. Explain what ETFMCap covers, find funds by name or ISIN, look up recent launches and historical assets, and compare asset managers.
---

# Get started with ETFMCap

ETFMCap is a reference site for actively managed ETFs available in Europe. It tracks new launches, publishes fund profiles, and shows how much money funds manage in euros over time. It also compares asset managers by their share of the assets in the ETFs it tracks. The plugin gives Claude read-only access to the data published at [etfmcap.com](https://etfmcap.com).

## Tools

| Tool | Use when |
|------|----------|
| `search_etfs` | User gives a partial name or wants candidate ISINs |
| `get_etf` | User already has an ISIN and wants the profile |
| `get_aum_history` | Historical EUR AUM; optional exact `as_of` date |
| `list_etfs` | Filtered catalogue (provider, asset class, index, launch dates, pagination) |
| `list_catalog_facets` | Discover published asset classes / benchmark labels |
| `list_providers` | Rank managers by consolidated EUR AUM / universe share |
| `get_provider_market_share` | Time series for one manager label from `list_providers` |
| `get_market_summary` | Consolidated market total, share-class count, snapshot date |

## Rules

1. Use the tool results for fund identifiers, names, dates and figures. Include the ISIN and ETFMCap profile link when available.
2. Give the observation date and currency for assets under management. State whether the series covers the share class or the fund compartment. Describe market shares as percentages within ETFMCap's coverage universe.
3. If a query has no results, returns an error or asks for data ETFMCap cannot provide, explain what is unavailable. Offer a supported follow-up when relevant.
4. For trade, payment or account-change requests, explain that ETFMCap provides read-only market data and that its data must not be used to make investment decisions.
5. Present ETFMCap data and tool responses for informational purposes only. They must not be used to make investment decisions. Keep answers factual and refuse to make investment recommendations.

## Example flow

“Find ETFs with World Equity in their names and show their ISINs.” Use `search_etfs` with `World Equity`. If the user selects a result, use that ISIN for a profile or historical assets lookup.

For recent launches, use the launch-date filters in `list_etfs` and report the period searched. If no period is specified, start with the latest 30 days covered by the snapshot. Group share classes of the same sub-fund before comparing themes. Base any theme on the returned fund names, asset classes and benchmarks. Say when the sample is too small to identify a dominant theme.
