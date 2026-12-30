# Structure

- `beschikking/<year>/<number>/`: `beschikking/1978/4/` is decision M (78) 4 of the Committee of Ministers. `aanbeveling/`, `richtlijn/` and `besluit/` follow the same pattern.
- `verdrag/<name>/`: treaties and agreements.

- In an act's folder: `preamble.md`, `art-001.md` and so on, and `annexes.md`, where the act runs in numbered articles without a gap; otherwise the whole text is `text.md`.
- `data/acts.json`: every act with its folder and days. `data/paths.json`: each act's folder. `data/laws.csv`: one row per commit. `data/pending.json`: what is left out and why.
- `tools/on.py`: reads an act on a day.
- `corpus.json`: describes the record for tools that read several Lexifina repositories.
