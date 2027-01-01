# Benelux Union

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds the law of the Benelux Union (Belgium, the Netherlands and Luxembourg): its founding treaties and the acts in its legal register, mostly in Dutch.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `beschikking/` | decisions of the Committee of Ministers, by year and number | 623 |
| `aanbeveling/` | recommendations of the Committee of Ministers, by year and number | 144 |
| `verdrag/` | treaties and agreements | 52 |
| `besluit/` | other decisions | 7 |
| `richtlijn/` | directives of the Committee of Ministers | 5 |
| `overig/` | other acts | 1 |

Each act is one commit, credited to the act and dated by the day it took effect. 321 of the acts have ended: a second commit marks the day after the last day in force and leaves a short note in the folder. To read an act on a day: `python tools/on.py 2012-01-01 verdrag/1958-treaty`.

Language: Dutch (828), English (4).

## Limits of this record

- Each act is given as it was adopted. A later act that amends it is its own act here and does not change the earlier text.
- The register gives Dutch and French versions; this repository holds the Dutch. The 1958 treaty and its protocols are in English, from the United Nations Treaty Series.
- An act's end is the day the register gives. Where the register gives none, the act is shown as in force.
- 9 known acts are left out, each with the reason, in `data/pending.json`.
- 125 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit's `Text-source:` says so.
