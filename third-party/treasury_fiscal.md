# U.S. Treasury Fiscal Data - Data Agreement

## Provider
Bureau of the Fiscal Service, U.S. Department of the Treasury

## URL
https://api.fiscaldata.treasury.gov/services/api/fiscal_service

## Terms of Service URL
- Fiscal Data: https://fiscaldata.treasury.gov/about-us/
- TreasuryDirect Web API (auction results, named below): https://www.treasurydirect.gov/legal-information/developers/web-api-terms

## License
US Gov Public Domain. Fiscal Data's data are "available to copy, adapt, redistribute, or otherwise use for non-commercial and commercial purposes."

## Data We Collect
Read every six hours from Fiscal Data:
- Treasury buyback operations with results (the newest ten)
- Monthly interest expense on the public debt
- Total public debt outstanding (Debt to the Penny, the newest five days)

Auction results from TreasuryDirect's securities service are not read today. When they are, the TreasuryDirect Web API terms apply.

## How We Use It
Public finance signal in DRM3 products. Each figure is a dated record of the Treasury's own published number.

## Commercial Use
Yes. Fiscal Data: "non-commercial and commercial purposes". The API is "offered free, without restriction".

## Redistribution
Yes. Fiscal Data: "available to copy, adapt, redistribute".

## Attribution Required
Not stated by Fiscal Data. Each record names the Bureau of the Fiscal Service as its source. The TreasuryDirect Web API terms allow naming the Fiscal Service as the source and forbid implying its endorsement.

## Rate Limits
- No API key: Fiscal Data "does not require a user account or registration for a token"
- No documented rate limits
- Read every six hours

## Key Restrictions
- Do not imply Treasury or Fiscal Service endorsement
- Do not present modified figures as the Treasury's own

## Last Reviewed
2026-12-07
