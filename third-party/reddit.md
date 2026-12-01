# Reddit - Data Agreement

## Provider
Reddit, Inc.

## URL
https://www.reddit.com/

## Terms of Service URL
https://www.reddit.com/wiki/api-terms

## License
API ToS (proprietary, revised 2023 with commercial pricing)

## Data We Collect
None since 2026-12-01. The collector read the public RSS feeds of specified subreddits (post titles, scores, comment counts, timestamps, subreddit metadata), never the OAuth2 API. Reddit stopped serving those feeds to readers without a login on 2026-11-17, and access under its terms needs an approved OAuth2 app and a commercial agreement, neither held, so the source is switched off. Rows collected before 2026-11-17 remain in the archive.

## How We Use It
Social sentiment signal in DRM3 products. Reddit data provides public discourse context for topics relevant to our domain intelligence. Aggregated sentiment scores and trending topic detection, not individual post display.

## Commercial Use
RISK FLAG. Reddit's 2023 API changes introduced commercial pricing for API access used in commercial products. Free tier (100 requests/minute with OAuth) is intended for personal use, hobbyist projects, and academic research. Commercial use at scale requires a paid API agreement with Reddit.

## Redistribution
Restricted. Reddit's API terms prohibit redistribution of Reddit content to third parties. We cannot serve raw Reddit posts/comments via our API. Derived signals (aggregated sentiment scores, trend indicators) that do not contain Reddit content verbatim are likely permissible but exist in a gray area.

## Attribution Required
Yes. Reddit's API terms require attribution when displaying Reddit content. If we display any Reddit-sourced information, must credit Reddit.

## Rate Limits
- Free tier (OAuth): 100 requests per minute
- Must include descriptive User-Agent header
- Must use OAuth2 (not unauthenticated access)
- Commercial tier: higher limits per agreement

## Key Restrictions
- CANNOT use Reddit data to train AI/ML models (explicitly prohibited since 2023)
- CANNOT redistribute raw Reddit content to third parties
- CANNOT sell or sublicense Reddit data
- CANNOT use data for surveillance or tracking individuals
- Commercial use requires a paid agreement
- Must comply with Reddit's Content Policy in how data is presented
- Must not exceed rate limits or circumvent access controls

## Last Reviewed
2026-04-02
