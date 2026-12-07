# Colombia Public Holidays - Data Agreement

## Provider
The law of Colombia. Since 2026-12-07 the dates are computed from two laws, with no data supplier:
- Ley 51 de 1983, article 1 (the paid holidays, and the ones moved to the following Monday)
- Ley 2578 de 2026, article 6 (9 July, Nuestra Señora del Rosario de Chiquinquirá, a national holiday from 2026, moved under Ley 51 de 1983)

Before 2026-12-07 19:58 UTC the dates were read from Nager.Date's Web API (Tino Hager, nager software solutions, Austria).

## URL
No upstream. The laws:
- Ley 51 de 1983: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=4954
- Ley 2578 de 2026: Diario Oficial No. 53.510, 2 June 2026

## Terms of Service URL
Ley 23 de 1982, article 41: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431

## License
Colombian law may be reproduced by anyone. Ley 23 de 1982, article 41: "Es permitido a todos reproducir la Constitución, Leyes, Decretos, ordenanzas, acuerdos, reglamentos, demás actos administrativos y decisiones judiciales, bajo la obligación de conformarse puntualmente con la edición oficial, siempre y cuando no esté prohibido."

## Data We Collect
Nothing is collected. Once a day the collector computes Colombia's national public holidays from three days ago to 120 days ahead: the date, the Spanish and English names, the weekday, whether the law moved the day to a Monday and from which date, whether it makes a long weekend, and the law and article it rests on. 19 holidays a year from 2026.

## How We Use It
Calendar signal in DRM3 products for Colombia: the holidays and three-day weekends that shape travel, retail and the news week.

## Commercial Use
Yes. The dates are the law's; the law may be reproduced.

## Redistribution
Yes, under Ley 23 de 1982, article 41.

## Attribution Required
No. Each record names the law and article it rests on.

## Rate Limits
- None: no request is made
- Computed once a day

## Key Restrictions
- The computation follows the official edition of each law; a change in the law, or a ruling of the Constitutional Court on Ley 2578 de 2026, changes the dates
- Nager.Date is not read: its terms require active sponsorship for commercial use

## Last Reviewed
2026-12-07
