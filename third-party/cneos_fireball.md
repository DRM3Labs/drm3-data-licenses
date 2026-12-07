# NASA JPL Fireball Data (CNEOS) - Data Agreement

## Provider
NASA Jet Propulsion Laboratory (JPL), Solar System Dynamics group, for the Center for Near Earth Object Studies (CNEOS)

## URL
https://ssd-api.jpl.nasa.gov/doc/fireball.html

## Terms of Service URL
https://ssd-api.jpl.nasa.gov/ (Fair Use Policy for all SSD APIs); citation form at https://ssd.jpl.nasa.gov/about/

## License
JPL SSD API Fair Use Policy. No separate license for the data is stated.

## Data We Collect
The 50 newest fireballs (bolides, objects that burned up in the atmosphere) detected by US Government sensors: the time, the location, the altitude, the velocity and the energy.

## How We Use It
Space and planetary defense signal in DRM3 products. Each fireball is a dated record of an atmospheric impact.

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
