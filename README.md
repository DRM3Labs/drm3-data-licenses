# DRM3 Data Licenses

Data source licenses and terms of use for [Signals](https://signals.data.drm3.network), the DRM3 open data ingestor.

Every data source ingested by Signals is documented here with its license type, restrictions, and terms URL. All fetched data is provenance-signed with Ed25519 per-row receipts.

## Sources by Category

### Government (10 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Congress.gov](third-party/congress.md) | US Gov Public Domain | Yes | No | [api.congress.gov](https://api.congress.gov/) |
| [Federal Register](third-party/federal-register.md) | US Gov Public Domain | No | No | [federalregister.gov](https://www.federalregister.gov/developers) |
| [FRED](third-party/fred.md) | Free API | Yes | Yes | [fred.stlouisfed.org](https://fred.stlouisfed.org/docs/api/) |
| [GovInfo](third-party/govinfo.md) | US Gov Public Domain | Yes | No | [api.govinfo.gov](https://api.govinfo.gov/) |
| [GSA .gov](third-party/gsa-gov.md) | US Gov Public Domain | No | No | [gsa.gov](https://www.gsa.gov/technology/government-it-initiatives/digital-strategy) |
| [SEC EDGAR](third-party/sec-edgar.md) | US Gov Public Domain | No | No | [sec.gov/edgar](https://www.sec.gov/edgar/searchedgar/accessing-edgar-data.htm) |
| [US Census](third-party/census.md) | US Gov Public Domain | No | No | [census.gov/data](https://www.census.gov/data/developers.html) |
| [USAspending.gov](third-party/usaspending.md) | CC0 1.0 Universal | No | No* | [api.usaspending.gov](https://api.usaspending.gov/api/v2/) |
| [Government RSS Feeds](third-party/gov_rss.md) | US Gov Public Domain, the Supreme Court's own pages included (since 2026-12-07); SCOTUSblog proprietary (not read since 2026-12-07) | No | Requested | One link a publisher, in the source doc |
| [U.S. Treasury Fiscal Data](third-party/treasury_fiscal.md) | US Gov Public Domain | No | No | [fiscaldata.treasury.gov](https://fiscaldata.treasury.gov/about-us/) |

\* No attribution for the CC0 body of the data. Award/recipient-level records carry
embedded Dun & Bradstreet fields under their own attribution notice - not ingested today,
see the carve-out in the source doc before adding them.

### Financial (6 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Binance](third-party/binance.md) | API ToS | No | Yes | [binance.com/terms](https://www.binance.com/en/terms) |
| [Etherscan](third-party/etherscan.md) | API ToS | Yes | Yes | [etherscan.io/terms](https://etherscan.io/terms) |
| [FDIC](third-party/fdic.md) | US Gov Public Domain | No | No | [fdic.gov](https://www.fdic.gov/policies/information/) |
| [NASDAQ](third-party/nasdaq.md) | FTP Public | No | No | [nasdaqtrader.com](https://www.nasdaqtrader.com/Trader.aspx?id=FTPdirectory) |
| [mempool.space](third-party/mempool.md) | API ToS | No | No | [mempool.space/terms-of-service](https://mempool.space/terms-of-service) |
| [Colombia TRM](third-party/co_trm.md) | CC BY-SA 4.0 | No | Yes | [datos.gov.co](https://herramientas.datos.gov.co/terminos) |

### Environmental (3 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Open-Meteo](third-party/open-meteo.md) | CC BY 4.0 | No | Yes | [open-meteo.com/terms](https://open-meteo.com/en/terms) |
| [USGS Earthquakes](third-party/usgs-earthquakes.md) | US Gov Public Domain | No | No | [earthquake.usgs.gov](https://earthquake.usgs.gov/fdsnws/event/1/) |
| [USGS Water](third-party/usgs-water.md) | US Gov Public Domain | No | No | [waterservices.usgs.gov](https://waterservices.usgs.gov/) |

### Space (5 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [CelesTrak Reentries](third-party/celestrak_reentry.md) | Usage policy | No | No | [celestrak.org](https://celestrak.org/usage-policy.php) |
| [CNEOS Close Approaches](third-party/cneos_close_approach.md) | JPL Fair Use Policy | No | Yes | [ssd-api.jpl.nasa.gov](https://ssd-api.jpl.nasa.gov/) |
| [CNEOS Fireballs](third-party/cneos_fireball.md) | JPL Fair Use Policy | No | Yes | [ssd-api.jpl.nasa.gov](https://ssd-api.jpl.nasa.gov/) |
| [CNEOS Sentry](third-party/cneos_sentry.md) | JPL Fair Use Policy | No | Yes | [ssd-api.jpl.nasa.gov](https://ssd-api.jpl.nasa.gov/) |
| [NOAA SWPC Kp Index](third-party/noaa_swpc_kp.md) | US Gov Public Domain | No | No | [weather.gov/disclaimer](https://www.weather.gov/disclaimer) |

### Health (2 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Food and Drug Recalls](third-party/food_recall.md) | CC0 1.0 (openFDA); US Gov (FSIS) | No | Requested | [open.fda.gov/terms](https://open.fda.gov/terms/) |
| [Nutrition Studies](third-party/nutrition_study.md) | Public domain (NCBI); EMBL-EBI terms; ClinicalTrials.gov terms | No | Yes | [ncbi.nlm.nih.gov](https://www.ncbi.nlm.nih.gov/home/about/policies/) |

### Sports (2 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Final Scores from the News](third-party/news_finals.md) | Read from the news feeds publishers syndicate; two outlets must agree (since 2026-12-08) | No | Article addresses kept | [news-sourcing.md](news-sourcing.md) |
| [Sports Results](third-party/sports_results.md) | API ToS (API-Sports); MLBAM non-commercial (not read since 2026-12-07) | Yes | No | [api-sports.io/terms](https://api-sports.io/terms) |

### Social (3 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [GDELT](third-party/gdelt.md) | Free / Academic | No | Yes | [gdeltproject.org](https://www.gdeltproject.org/) |
| [GitHub Activity](third-party/github-activity.md) | API ToS | No | Yes | [docs.github.com](https://docs.github.com/en/rest/overview/resources-in-the-rest-api) |
| [Reddit](third-party/reddit.md) | API ToS | No | Yes | [reddit.com/wiki/api-terms](https://www.reddit.com/wiki/api-terms) |

### AI (1 source)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Venice AI Catalog](third-party/venice.md) | API ToS (factual metadata) | No | No | [venice.ai/legal/tos](https://venice.ai/legal/tos) |

### Prediction (1 source)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Polymarket](third-party/polymarket.md) | Free API | No | No | [polymarket.com/terms](https://polymarket.com/terms) |

### Security (5 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [Cisco Umbrella](third-party/umbrella.md) | Free Top 1M | No | No | [umbrella.cisco.com](https://umbrella.cisco.com/) |
| [Google Safe Browsing](third-party/safe-browsing.md) | API ToS | Yes | Yes | [developers.google.com](https://developers.google.com/safe-browsing/v4/terms) |
| [Majestic](third-party/majestic.md) | Free Million CSV | No | Yes | [majestic.com/terms](https://majestic.com/terms-of-use) |
| [Mozilla Observatory](third-party/mozilla-observatory.md) | MPL 2.0 | No | No | [observatory.mozilla.org](https://observatory.mozilla.org/) |
| [Tranco](third-party/tranco.md) | Free / Academic | No | Yes | [tranco-list.eu](https://tranco-list.eu/) |

### Other (3 sources)

| Source | License | Key | Attribution | Terms |
|--------|---------|-----|-------------|-------|
| [CoinGecko](third-party/coingecko.md) | API ToS | Yes | Yes | [coingecko.com/terms](https://www.coingecko.com/en/terms) |
| [Google Custom Search](third-party/google-search.md) | API ToS | Yes | Yes | [developers.google.com](https://developers.google.com/custom-search/v1/terms) |
| [Colombia Public Holidays](third-party/co_holidays.md) | Colombian law, free to reproduce (computed from Ley 51 de 1983 and Ley 2578 de 2026 since 2026-12-07; Nager.Date not read) | No | No | [Ley 23 de 1982, art. 41](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431) |

**Total: 41 sources across 11 categories.**

## Other input classes

The tables above cover the open-data sources ingested by Signals. Two other classes of input carry
their own basis, documented here so a downstream data agreement can point at one place:

- **[News sourcing posture](news-sourcing.md)** - the syndicated news feeds the DRM3 news pipeline
  reads, the machine-readable consent it checks before reading, and the opt-out.
- **[First-party instrument data](first-party.md)** - domain and DNS intelligence, public-network
  scans, and federal spending, measured directly by DRM3's own instruments.

## License Types

- **US Gov Public Domain** - Federal government data, no restrictions
- **CC BY 4.0** - Free to use with attribution (Open-Meteo)
- **CC BY-SA 4.0** - Free to use with attribution; shared adaptations carry the same license (Colombia TRM)
- **CC0 1.0** - Public domain dedication (USAspending.gov, openFDA)
- **JPL Fair Use Policy / Usage policy** - Rules for automated access with no stated data license (NASA JPL, CelesTrak)
- **API ToS** - Proprietary terms, typically allows display but not raw resale
- **Free / Academic** - Open for non-commercial use, attribution expected
- **MPL 2.0** - Mozilla Public License, open source
- **FTP Public** - Publicly available FTP data (NASDAQ)
- **Free Top 1M / Free Million CSV** - Freely distributed ranking datasets

## How We Use This Data

All data is:
1. **Fetched** via public APIs on a scheduled cadence
2. **Signed** with Ed25519 per-row provenance receipts (row-level attestation)
3. **Rolled up** into Merkle trees per batch
4. **Stored** in a 7-day hot cache and a permanent archive
5. **Served** via authenticated API with provenance verification

We do NOT resell raw data. All data is transformed via provenance signing and aggregation.

## Links

Two of these pages are open to anyone. The dashboard and the API playground sit behind the Signals sign-in; the sign-in page issues a key.

- [Signing Keys](https://signals.data.drm3.network/.well-known/signals-3p-keys.json) (open)
- [Health](https://signals.data.drm3.network/health) (open)
- [Signals Dashboard](https://signals.data.drm3.network) (sign in)
- [API Playground](https://signals.data.drm3.network/api) (sign in)
