# Nutrition Studies (PubMed, Europe PMC and ClinicalTrials.gov) - Data Agreement

## Provider
- National Center for Biotechnology Information (NCBI), U.S. National Library of Medicine: PubMed through E-utilities
- EMBL's European Bioinformatics Institute (EMBL-EBI): Europe PMC's REST API
- U.S. National Library of Medicine, National Institutes of Health: ClinicalTrials.gov API v2

## URL
- https://www.ncbi.nlm.nih.gov/books/NBK25501/
- https://www.ebi.ac.uk/europepmc/webservices/rest/
- https://clinicaltrials.gov/data-api/api

## Terms of Service URL
- NCBI: https://www.ncbi.nlm.nih.gov/home/about/policies/
- EMBL-EBI: https://www.ebi.ac.uk/about/terms-of-use/
- ClinicalTrials.gov: https://clinicaltrials.gov/about-site/terms-conditions

## License
- NCBI: data "within the public domain"; "may be freely distributed and copied". NLM "does not claim the copyright on the abstracts in PubMed; however, journal publishers or authors may."
- EMBL-EBI: "no additional restrictions on the use or redistribution of the data" beyond those of the data's owner.
- ClinicalTrials.gov: its terms and conditions, accepted by downloading the data; the data are offered "at no charge". The data carry "an international copyright outside the United States".

## Data We Collect
Records that a study exists, read hourly: from Europe PMC's mirror of PubMed (PubMed's E-utilities when Europe PMC does not answer), recent randomized trials, meta-analyses and systematic reviews on nutrition, diet, obesity and metabolism (title, journal, design, date and identifier), and recently updated nutrition, obesity and diabetes trials on ClinicalTrials.gov (title, status, design, date and NCT number). From a paper's abstract, the fields it states: the sample size, the duration, the primary outcome, the funder and the authors' own results sentence. Never a full text.

## How We Use It
Science signal in DRM3 products. A study is reported as a study (its design, its journal or registry and its date), never as advice.

## Commercial Use
- NCBI: not restricted for public domain data; abstracts may be under their publishers' copyright.
- EMBL-EBI: not stated.
- ClinicalTrials.gov: not stated; the terms set the conditions below.

## Redistribution
- NCBI: "may be freely distributed and copied", with acknowledgment.
- EMBL-EBI: no restriction beyond the data owner's.
- ClinicalTrials.gov: under the conditions below.

## Attribution Required
Yes.
- NCBI: "NLM be given appropriate acknowledgment"; "NCBI's Disclaimer and Copyright notice must be evident to users of your service".
- EMBL-EBI: "EMBL-EBI expects attribution (e.g. in publications, services or products)".
- ClinicalTrials.gov: "Attribute the source of the data as ClinicalTrials.gov".

## Rate Limits
- NCBI: "Make no more than 3 requests every 1 second" without a key (10 a second with one); include the `tool` and `email` parameters; runs of more than 100 requests on weekends or 9 pm to 5 am Eastern on weekdays
- EMBL-EBI: use that stops service to others "will result in the user being blocked"
- ClinicalTrials.gov: no documented rate limit, no key
- Every NCBI call carries `tool` and `email`, and a key when one is set; read hourly

## Key Restrictions
- ClinicalTrials.gov requires keeping the data current, displaying the date the data were processed, and stating any changes made to them
- ClinicalTrials.gov forbids claiming "proprietary rights" in the data and using extracted email addresses for marketing
- PubMed abstracts may be under their publishers' copyright; a record carries the citation and at most the authors' one results sentence, never the abstract
- Do not imply NIH, NLM or EMBL-EBI endorsement

## Last Reviewed
2026-12-07
