# Government RSS Feeds - Data Agreement

## Provider
Seven publishers, each with its own terms:
- Congressional Budget Office (CBO), US Congress
- U.S. Government Accountability Office (GAO)
- Board of Governors of the Federal Reserve System
- The White House
- Cybersecurity and Infrastructure Security Agency (CISA), Department of Homeland Security
- U.S. Department of the Treasury
- SCOTUSblog (Dispatch Media, Inc., a private publisher)

## URL
- https://www.cbo.gov/publications/all/rss.xml
- https://www.gao.gov/rss/reports.xml
- https://www.federalreserve.gov/feeds/press_all.xml and https://www.federalreserve.gov/feeds/speeches.xml
- https://www.whitehouse.gov/news/feed/
- https://www.cisa.gov/cybersecurity-advisories/all.xml
- https://home.treasury.gov (press releases)
- https://www.scotusblog.com/feed/

## Terms of Service URL
- CBO: https://www.cbo.gov/about/privacy-security-and-copyright-policies
- GAO: https://www.gao.gov/copyright
- Federal Reserve: https://www.federalreserve.gov/disclaimer.htm
- White House: https://www.whitehouse.gov/copyright/
- CISA: https://www.cisa.gov/linking-policy and https://www.cisa.gov/notification
- Treasury: https://home.treasury.gov/subfooter/site-policies-and-notices
- SCOTUSblog: https://www.scotusblog.com/terms (last revised Sept. 11, 2026)

## License
- CBO, GAO, Federal Reserve, White House, CISA, Treasury: US government works, not protected by copyright in the United States. GAO: "not protected by copyright law in the United States". Federal Reserve: "in the public domain and may be copied and distributed without permission". White House: "government-produced materials appearing on this site are not copyright protected"; third-party content on the site is CC BY 3.0 except where noted. CISA: "a public domain website"; its content is TLP:CLEAR, which "Recipients may share ... without restriction, subject to copyright controls". Treasury's site policies state no reuse terms; its press releases are US government works.
- SCOTUSblog: proprietary. Its terms grant use "solely for your own personal, noncommercial use".

## Data We Collect
Feed items only: each item's title, link, publication date and summary as the feed publishes it, read hourly. Never the full article behind the link. The SCOTUSblog feed is not read since 2026-12-07 19:58 UTC: its terms limit use to personal, noncommercial use.

## How We Use It
Government and policy signal in DRM3 products. Each item is a dated record that a publisher released a report, a statement, an advisory or a speech, with a link back to the publisher.

## Commercial Use
- US government feeds: Yes. US government works carry no copyright restriction on commercial use.
- SCOTUSblog: No. Its terms say users will not "license, sell, rent, lease, transfer, assign, distribute, host, or otherwise commercially exploit the Services".

## Redistribution
- US government feeds: Yes. GAO and CBO material "may be copied and distributed in their entirety without permission"; the Federal Reserve's "may be copied and distributed without permission".
- SCOTUSblog: No. Its terms say "no part of the Services may be copied, reproduced, distributed, republished, downloaded, displayed, posted or transmitted" without its consent.

## Attribution Required
Requested by the government publishers: CBO asks to be "acknowledged as the source", GAO to be "cited as the source", the Federal Reserve to be cited "as the source". Each item keeps its publisher's name and link.

## Rate Limits
- No API key required
- No documented rate limits on the feeds
- Read once an hour

## Key Restrictions
- Seals and logos (Federal Reserve, CISA, GAO) need the agency's permission; they are not used
- Do not imply endorsement by any agency
- Third-party images and content on government sites may carry their own copyright
- SCOTUSblog's terms forbid automated collection ("spiders, robots, scrapers, crawlers") except by public search engines, and limit use to personal, noncommercial use

## Last Reviewed
2026-12-07
