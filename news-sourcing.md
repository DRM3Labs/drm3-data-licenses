# News sourcing posture

DRM3's news pipeline reads the RSS and Atom feeds that publishers choose to syndicate and distills
them into a record of facts. This page states the posture under which that happens. It is the news
counterpart to the open-data source licenses in this register.

## What we do

- **We read syndicated feeds, not pages behind logins.** We read the open feeds publishers publish for
  machines. We do not scrape pages behind a login or a paywall.
- **We publish facts and cross-source synthesis, not articles.** A published piece is written from
  facts and how they line up across sources, with attribution and a link back to each source. We do
  not republish a publisher's article text.
- **Every source is credited and linked back.** Each fact and each piece names its source and links to
  the publisher.

## Machine-readable consent, checked before we read

Before fetching, we check the signals a publisher can set to reserve their content:

- `robots.txt`
- `ai.txt` (the TDM Reservation Protocol)
- `TDM-Reservation` HTTP headers
- `X-Robots-Tag`

If a publisher reserves their content by any of these, we honor it.

## Block us and you are out, automatically

If a domain turns an automated reader away, we treat that as a no and stop reading it. This is
automatic and permanent until the publisher lifts it.

## Opt out is a full stop

A publisher can opt a feed out at any time through
[drm3.io/publisher-opt-out](https://drm3.io/publisher-opt-out). An opt-out is a full stop, not a
negotiation: we stop reading the feed and exclude it from future reads. We honor removals promptly.

## Not a substitute for the source

A signed provenance receipt on a fact proves who filed it and that it has not changed. It never claims
the fact is true, and it never replaces the source. Our pieces link back to the publishers so a reader
can go to the source.
