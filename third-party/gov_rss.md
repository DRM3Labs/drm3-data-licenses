# Government RSS Feeds - Data Agreement

## Provider
Eight publishers, each with its own terms:
- Congressional Budget Office (CBO), US Congress
- U.S. Government Accountability Office (GAO)
- Board of Governors of the Federal Reserve System
- The White House
- Cybersecurity and Infrastructure Security Agency (CISA), Department of Homeland Security
- U.S. Department of the Treasury
- Supreme Court of the United States (since 2026-12-07)
- SCOTUSblog (Dispatch Media, Inc., a private publisher; not read since 2026-12-07)

## URL
- https://www.cbo.gov/publications/all/rss.xml
- https://www.gao.gov/rss/reports.xml
- https://www.federalreserve.gov/feeds/press_all.xml and https://www.federalreserve.gov/feeds/speeches.xml
- https://www.whitehouse.gov/news/feed/
- https://www.cisa.gov/cybersecurity-advisories/all.xml
- https://home.treasury.gov (press releases)
- https://www.supremecourt.gov: the slip opinions (/opinions/slipopinion/), the opinions relating to orders (/opinions/relatingtoorders/), the orders of the term (/orders/ordersofthecourt/) and the press releases (/publicinfo/press/pressreleases.aspx)
- https://www.scotusblog.com/feed/ (not read since 2026-12-07)

## Terms of Service URL
- CBO: https://www.cbo.gov/about/privacy-security-and-copyright-policies
- GAO: https://www.gao.gov/copyright
- Federal Reserve: https://www.federalreserve.gov/disclaimer.htm
- White House: https://www.whitehouse.gov/copyright/
- CISA: https://www.cisa.gov/linking-policy and https://www.cisa.gov/notification
- Treasury: https://home.treasury.gov/subfooter/site-policies-and-notices
- Supreme Court: https://www.supremecourt.gov/policies/web_policies_and_notices.aspx and https://www.supremecourt.gov/robots.txt
- SCOTUSblog: https://www.scotusblog.com/terms (last revised Sept. 11, 2026)

## License
- CBO, GAO, Federal Reserve, White House, CISA, Treasury: US government works, not protected by copyright in the United States. GAO: "not protected by copyright law in the United States". Federal Reserve: "in the public domain and may be copied and distributed without permission". White House: "government-produced materials appearing on this site are not copyright protected"; third-party content on the site is CC BY 3.0 except where noted. CISA: "a public domain website"; its content is TLP:CLEAR, which "Recipients may share ... without restriction, subject to copyright controls". Treasury's site policies state no reuse terms; its press releases are US government works.
- Supreme Court: US government works, not protected by copyright in the United States (17 U.S.C. 105). Its opinions and orders are the Court's own decisions.
- SCOTUSblog: proprietary. Its terms grant use "solely for your own personal, noncommercial use".

## Data We Collect
Feed items only: each item's title, link, publication date and summary as the feed publishes it, read hourly. Never the full article behind the link. The SCOTUSblog feed is not read since 2026-12-07 19:58 UTC: its terms limit use to personal, noncommercial use.

From the Supreme Court's site, which serves no feed a robot may read, the four list pages a reader opens: for each opinion its case name, docket number, date, link to the PDF and the summary the Court gives in the link; for each order and press release its title, date and link. Never the PDF itself. The newest ten items of the last 60 days a page (press releases: five of the last 365 days), read hourly since 2026-12-07.

## How We Use It
Government and policy signal in DRM3 products. Each item is a dated record that a publisher released a report, a statement, an advisory or a speech, with a link back to the publisher.

## Commercial Use
- US government feeds and the Supreme Court: Yes. US government works carry no copyright restriction on commercial use.
- SCOTUSblog: No. Its terms say users will not "license, sell, rent, lease, transfer, assign, distribute, host, or otherwise commercially exploit the Services".

## Redistribution
- US government feeds and the Supreme Court: Yes. GAO and CBO material "may be copied and distributed in their entirety without permission"; the Federal Reserve's "may be copied and distributed without permission".
- SCOTUSblog: No. Its terms say "no part of the Services may be copied, reproduced, distributed, republished, downloaded, displayed, posted or transmitted" without its consent.

## Attribution Required
Requested by the government publishers: CBO asks to be "acknowledged as the source", GAO to be "cited as the source", the Federal Reserve to be cited "as the source". Each item keeps its publisher's name and link.

## Rate Limits
- No API key required
- No documented rate limits on the feeds
- Read once an hour
- Supreme Court: robots.txt is read before every read and obeyed; it asks a crawl delay of 1 second and disallows /images/, /rss/ and /cdn/. The four pages are asked one at a time, at least 1 second apart, as DRM3Bot

## Key Restrictions
- Seals and logos (Federal Reserve, CISA, GAO) need the agency's permission; they are not used
- Do not imply endorsement by any agency
- Third-party images and content on government sites may carry their own copyright
- Supreme Court: a page under a robots.txt Disallow is not asked; its RSS feeds sit under one and are not read
- SCOTUSblog's terms forbid automated collection ("spiders, robots, scrapers, crawlers") except by public search engines, and limit use to personal, noncommercial use

## Last Reviewed
2026-12-07
