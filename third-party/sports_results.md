# Sports Results (API-Sports and MLB Stats API) - Data Agreement

## Provider
- API-Sports (api-sports.io, api-football.com), a French company: soccer, American football and baseball results
- MLB Advanced Media, L.P. (MLBAM): the MLB Stats API, for MLB standings

## URL
- https://v3.football.api-sports.io, https://v1.american-football.api-sports.io, https://v1.baseball.api-sports.io
- https://statsapi.mlb.com/api/v1/standings

## Terms of Service URL
- API-Sports: https://api-sports.io/terms and https://www.api-football.com/terms
- MLB Stats API: http://gdx.mlb.com/components/copyright.txt (the notice every Stats API answer points to)

## License
- API-Sports: API terms of service, governed by French law. The terms say: "We do not provide a 'license' for the use and publication of the data … on applications, websites or any other products made by the user."
- MLB Stats API: proprietary. "The accounts, descriptions, data and presentation in the referring page (the "Materials") are proprietary content of MLB Advanced Media, L.P".

## Data We Collect
None since 2026-12-07 19:58 UTC. Before that the collector read:
- API-Sports: final scores of the day's games in a fixed list of leagues: the teams, the score, the league and the date. Each final game is recorded once.
- MLB Stats API: the regular-season standings of each MLB team: wins, losses and place in its division.

It stopped because neither source's terms grant a license to publish the data in DRM3's products.

Since 2026-12-08 final scores come from the news DRM3 already holds, when two separate outlets agree:
[Final Scores from the News](news_finals.md). Standings have no replacement.

## How We Use It
Sports signal in DRM3 products. Each final game and each standing is a dated record of a result.

## Commercial Use
- API-Sports: the terms grant no license to publish the data in a user's products. "The resale of our data without permission is not permitted." Betting, TV, fantasy or mass-media use "may require additional licenses from the relevant rights holders".
- MLB Stats API: No. "Only individual, non-commercial, non-bulk use of the Materials is permitted and any other use of the Materials is prohibited without prior written authorization from MLBAM."

## Redistribution
- API-Sports: resale is not permitted without permission.
- MLB Stats API: not permitted without MLBAM's prior written authorization.

## Attribution Required
Not stated by either provider. Each record names its source.

## Rate Limits
- API-Sports: an API key is required. The Free plan allows 100 requests a day on each sport's host; sixteen a day are used on each.
- MLB Stats API: no key, no documented rate limit; read every three hours.

## Key Restrictions
- API-Sports: no license to publish the data in a user's products; no resale without permission; some uses need licenses from the leagues and other rights holders
- MLB Stats API: individual, non-commercial, non-bulk use only, unless MLBAM authorizes otherwise in writing

## Last Reviewed
2026-12-08
