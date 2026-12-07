# NASA JPL Sentry Impact Monitoring (CNEOS) - Data Agreement

## Provider
NASA Jet Propulsion Laboratory (JPL), Solar System Dynamics group, for the Center for Near Earth Object Studies (CNEOS)

## URL
https://ssd-api.jpl.nasa.gov/doc/sentry.html

## Terms of Service URL
https://ssd-api.jpl.nasa.gov/ (Fair Use Policy for all SSD APIs); citation form at https://ssd.jpl.nasa.gov/about/

## License
JPL SSD API Fair Use Policy. No separate license for the data is stated.

## Data We Collect
Objects on the Sentry list with a Palermo scale value of -4 or more: each object with its cumulative impact probability and its Torino and Palermo scale values.

## How We Use It
Space and planetary defense signal in DRM3 products. Each row records an object JPL lists with a non-zero chance of Earth impact.

## Commercial Use
Not stated in the Fair Use Policy.

## Redistribution
Not stated in the Fair Use Policy.

## Attribution Required
Yes, a citation is asked: "NASA/JPL Solar System Dynamics. Data retrieved on (Downloaded Year, Month, Date). (Title of the Page). https://ssd.jpl.nasa.gov"

## Rate Limits
- No API key required
- "submit only one API request at a time (no simultaneous requests)"
- A "valid, application-specific User-Agent request header that includes correct product name, version, and contact information"
- Cache results and back off rather than retry; JPL "may rate-limit, throttle, or block"

## Key Restrictions
- "You may not embed these APIs in your website (per NASA CORS policy)": the API is called from a server, never from a reader's browser
- Do not imply NASA or JPL endorsement

## Last Reviewed
2026-12-07
