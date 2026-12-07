# CelesTrak Satellite Catalog (Reentries) - Data Agreement

## Provider
CelesTrak (Dr. T.S. Kelso). The catalog republishes the US Space Force satellite catalog (SATCAT).

## URL
https://celestrak.org/pub/satcat.csv

## Terms of Service URL
https://celestrak.org/usage-policy.php

## License
Not stated. CelesTrak publishes a usage policy for automated access, and no license for the data.

## Data We Collect
Rows of the satellite catalog that carry a decay date: satellites, rocket bodies and debris that have reentered the atmosphere, with the object's name, catalog number, owner, launch date, decay date and object type.

## How We Use It
Space and orbital debris signal in DRM3 products. A reentry is a dated record that an object left orbit.

## Commercial Use
Not stated in the usage policy.

## Redistribution
Not stated in the usage policy.

## Attribution Required
Not stated. Each record names CelesTrak and the SATCAT as its source.

## Rate Limits
- No API key required
- "only download data once per update"; "request compressed data whenever possible"
- Software must "immediately stop querying when it receives any non-HTTP 200 responses"; after a 500 or 503, wait at least 15 minutes
- Directory pages no "more than once per hour"
- Clients that ignore the policy are blocked at CelesTrak's firewall

## Key Restrictions
- Follow the usage policy above for every automated read
- Do not present the catalog as CelesTrak's or the US Space Force's own analysis

## Last Reviewed
2026-12-07
