# Lotto 6/49 Historical Dataset (1982-2026)

Regular Canadian Lotto 6/49 draw results from **1982-06-12 to 2026-12-12**: the draw date, the six main numbers and the bonus number.

Published for **research and development and educational purposes**. Please read the [disclaimer](#disclaimer) before using the data.

## Dataset overview

| | |
|---|---|
| Draws | 4,476 |
| Date range | 1982-06-12 to 2026-12-12 |
| Draw days in this file | Saturday, plus Wednesday from 1985-09-11 |
| File | `lotto_649_complete.csv` (UTF-8, one row per draw, oldest first) |
| Size | about 140 KB |

## Columns

| Column | Description | Format |
|---|---|---|
| Date | Draw date | ISO 8601, `YYYY-MM-DD` |
| Num1 - Num6 | The six main numbers, sorted ascending | Integer, 1-49 |
| Bonus | Bonus number | Integer, 1-49 |

Regular draws only. Some source files also list extra same-draw rows ("sequence 1-3", bonus number 0) for 2011-10-01 to 2013-02-27. Those 74 rows are not included.

## Quick start

```python
import pandas as pd

df = pd.read_csv("lotto_649_complete.csv", parse_dates=["Date"])
print(len(df), df["Date"].min().date(), df["Date"].max().date())
```

## Provenance and verification

| Period | Draws | Source |
|---|---|---|
| 1982-06-12 to 2018-06-20 | 3,591 | A `649.csv` results file |
| 2018-06-23 to 2026-12-12 | 885 | Public results websites. Per the compilation notes, draws up to 2026-10-14 were filled in or cross-checked against lottodatabase.com and ca.lottonumbers.com. The 17 newest draws (2026-10-17 to 2026-12-12) were checked on both lottery.ca and ca.lottonumbers.com, and the 10 newest (2026-11-11 to 2026-12-12) were also checked on the official WCLC results page (Lotto Spot). |

Checks run on the published file:

- Dates strictly increase, with no duplicate dates.
- The draw dates match the schedule exactly: every Saturday from 1982-06-12 and every Wednesday from 1985-09-11 is present, and no other dates appear (all gaps between draws are 3, 4 or 7 days). This checks the dates only, not the numbers.
- Each draw has six distinct main numbers in 1-49, sorted ascending. The bonus number is in 1-49 and is not one of the main numbers.

**Not verified:** the data has not been audited draw by draw against the lottery corporations' own records, and completeness was checked only against the draw schedule above, not against an official list of draws. Draws after 2018-06-20 rest mainly on the public websites listed above. Errors may remain.

## Changes since the initial release (November 2025)

The initial release held 3,622 draws and was missing 743 draws inside its own date range. This release replaces it.

| Change | Detail |
|---|---|
| Draws added | 854 in total: 743 missing from 1982-2025, 94 from 2025-11-22 to 2026-10-14, and 17 from 2026-10-17 to 2026-12-12 |
| Main numbers corrected | 7 draws: 2010-09-04, 2020-02-29, 2020-03-21, 2020-04-11, 2020-08-15, 2021-08-04, 2021-09-15 |
| Bonus number corrected | 2 draws: 1989-11-08 (32 to 2) and 2020-07-01 (32 to 35) |
| Dates corrected | A draw dated 2023-12-28 took place on 2022-12-28. A misspelled month on the 2020-02-05 draw was fixed. |
| Date format | Now ISO 8601 (`YYYY-MM-DD`), so dates sort correctly as text |

## Disclaimer

- **Purpose.** This dataset is published for research and development and educational purposes.
- **Unofficial.** It is an independent compilation. It is not produced, endorsed, sponsored or verified by, and is not affiliated with, any lottery operator or regulator (for example WCLC, OLG, BCLC, Loto-Quebec, Atlantic Lottery or the Interprovincial Lottery Corporation). "Lotto 6/49" and related names and marks belong to their owners and are used here only to identify the game.
- **No warranty.** The data is provided "as is", without warranty of any kind, and may contain errors or omissions. The official results published by the lottery operators always prevail. Do not use this file to check a ticket or to determine a prize.
- **No advice, no prediction.** Draws are random. Past results do not predict future draws. Nothing here is gambling, financial or legal advice, or a recommendation to play.
- **Sources.** Draw results are public facts. The dataset contains only those facts (date, numbers, bonus number), not the text, layout or ticket data of any website. The websites named above have their own terms of use, which apply to their sites. If you hold rights in any of this material and have a concern, please open an issue.
- **Your responsibility.** You are responsible for how you use the data, including compliance with applicable law and with the terms of any source you consult.

## Files

| File | Purpose |
|---|---|
| `lotto_649_complete.csv` | The dataset |
| `analysis_tools.py` | Basic number-frequency statistics |
| `update_system.py` | Add a draw by hand (ISO date, with validation) |
| `LICENSE` | MIT licence |

## Licence

MIT, see `LICENSE`. No ownership is claimed in the draw results themselves, which are public facts.
