# Food and Drug Recalls (openFDA and USDA FSIS) - Data Agreement

## Provider
- U.S. Food and Drug Administration (FDA), through openFDA
- U.S. Department of Agriculture, Food Safety and Inspection Service (FSIS)

## URL
- https://open.fda.gov/apis/food/enforcement/
- https://open.fda.gov/apis/drug/enforcement/
- https://www.fsis.usda.gov/science-data/developer-resources/recall-api

## Terms of Service URL
- openFDA: https://open.fda.gov/terms/ and https://open.fda.gov/apis/authentication/
- FSIS: https://www.fsis.usda.gov/science-data/developer-resources/recall-api

## License
- openFDA: "public domain and made available with a Creative Commons CC0 1.0 Universal dedication".
- FSIS: US government work. The FSIS recall API page and its data.gov record (https://catalog.data.gov/dataset/recall-api) state no license; works of the US government carry no copyright in the United States.

## Data We Collect
Recall records as each agency reports them, read hourly: FDA food enforcement reports, FDA drug enforcement reports for metabolic, weight and diabetes drugs, and FSIS meat, poultry and egg recalls. Each record carries the product, the firm, the reason, the classification, the report date and the initiation date where the agency gives one.

## How We Use It
Food and drug safety signal in DRM3 products. Each recall is a dated record of an agency's report, with a link to the agency's own page.

## Commercial Use
Yes. openFDA: "even for commercial purposes, all without asking permission". FSIS: no restriction stated on a US government work.

## Redistribution
Yes. CC0 for openFDA; no restriction stated for FSIS.

## Attribution Required
Not required for openFDA, which asks for: "Data provided by the U.S. Food and Drug Administration (https://open.fda.gov)". Each record names its agency.

## Rate Limits
- openFDA without a key: 240 requests per minute and 1,000 requests per day, per IP address
- openFDA with a key: 240 requests per minute and 120,000 requests per day, per key
- FSIS: no documented rate limits
- No key used; read hourly

## Key Restrictions
- Do not get around openFDA's limits
- openFDA notes that "some data on openFDA may not be public domain"; GMDN device names are not used
- Do not imply FDA or USDA endorsement
- A recall record states what the agency reported, never a finding about a firm

## Last Reviewed
2026-12-07
