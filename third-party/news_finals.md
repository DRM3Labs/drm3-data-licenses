# Final Scores from the News - Data Agreement

## Provider
No single provider. A final score is read from the news articles DRM3 already holds: the RSS and Atom feeds that
publishers syndicate, read under [the news sourcing posture](../news-sourcing.md). A score is stated only when two
separate outlets (two different web addresses) state the same winner and the same score.

## URL
None of its own. Each final points at the articles it was read from, by their addresses on each publisher's site.

## Terms of Service URL
- The news sourcing posture: [news-sourcing.md](../news-sourcing.md)
- A publisher's opt-out: https://drm3.io/publisher-opt-out

## License
No third-party license applies to the final itself. It is made from feeds publishers syndicate, under the same posture
as every news fact DRM3 publishes: we publish metadata and cross-source synthesis, not articles.

## Data We Collect
Nothing new is fetched. From the key points already drawn from each article, a final carries:
- the two teams, the score, the competition and the date of the game;
- how many outlets state that result and how many state another;
- the address of each agreeing outlet's article.

No sentence of any article is copied. A game two outlets do not agree on is not stated.

## How We Use It
Sports signal in DRM3 products: the scores on sports papers, the scoreboard, and final-score facts in the fact feed.
Since 2026-12-08 it takes the place of [Sports Results](sports_results.md) for final scores. It carries no league
standings.

## Commercial Use
Yes, on the same footing as every news fact in DRM3's products and fact feed.

## Redistribution
Yes, on the same footing as every news fact.

## Attribution Required
None from a licensor. Each final is kept with the address of every agreeing article.

## Rate Limits
None. Nothing is fetched beyond the feeds already read for the news.

## Key Restrictions
- A final is stated only when two separate outlets agree on the winner and the score
- A publisher that opts out or blocks DRM3's reader is not read again, so no later final stands on its articles
- The articles' words are never served

## Other sources read for final scores, 2026-12-08 (none is read)

| Source | License or terms | Use for publishing and selling | Attribution it needs |
|---|---|---|---|
| Wikidata structured data | CC0 1.0 (https://www.wikidata.org/wiki/Wikidata:Licensing: "All structured data ... is released into the public domain under Creative Commons Zero") | Yes | None required |
| Wikipedia results tables | CC BY-SA 4.0 (https://en.wikipedia.org/wiki/Wikipedia:Reusing_Wikipedia_content) and the Wikimedia Terms of Use | Yes, if the rows built from a table are shared under CC BY-SA 4.0 | A link to the page, the license notice with https://creativecommons.org/licenses/by-sa/4.0/, and a note that the material was changed |
| Major League Soccer (mlssoccer.com) | Terms of Service (https://www.mlssoccer.com/legal/) | No: "personal, noncommercial use only"; no robots or spiders "to harvest or otherwise collect information from the Services to be used for any commercial purpose" | Not applicable |
| Premier League (premierleague.com) | Terms and Conditions (https://www.premierleague.com/en/terms-and-conditions) | No: "must not be used in any other way, including for commercial purposes", including "creating a database ... that includes material downloaded" from the site | Not applicable |

Wikidata answers a robot only by an item's own number (`/wiki/Special:EntityData/`); its query service and API paths
are closed to robots in its robots.txt, and single league games rarely have an item. Wikipedia's season pages show
results as a home and away grid with no date for a game. Neither is read.

## Last Reviewed
2026-12-08
