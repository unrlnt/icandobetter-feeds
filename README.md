# iCanDoBetter feeds

Public data files for the political simulation game *iCanDoBetter*. **Data only — no code, no
personal data.** Updated automatically several times a day by the workflow in
`.github/workflows/update.yml`.

| File | Content |
| --- | --- |
| `v1/de.json` | Germany: poll average, Bundestag bills, Eurostat indicators |
| `v1/at.json` | Austria: poll average, Eurostat indicators |
| `v1/nl.json` | Netherlands: poll average, Eurostat indicators |
| `v1/uk.json` | United Kingdom: poll average |

Format: `schemaVersion` 1 (see `packages/content/src/schemas/feed.ts` in the game repository).
Every file lists its sources in `attribution`.

## Licences and attribution

These files are derived databases. Each source's licence applies to the data derived from it:

- **Polls, Germany:** Daten von [dawum.de](https://dawum.de) — Open Database License (ODbL 1.0).
  Derived poll data is therefore also published under the
  [ODbL](https://opendatacommons.org/licenses/odbl/1-0/).
- **Polls, Austria / Netherlands / UK:** averages compiled from the opinion-poll tables of the
  English Wikipedia and the pollsters cited there —
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Derived averages are CC BY-SA 4.0.
- **Legislation (Germany):** Deutscher Bundestag/Bundesrat – DIP (https://dip.bundestag.de).
  The data is available free of charge there; titles are unchanged, the classification into game
  topics is ours.
- **Economic indicators:** Eurostat (prc_hicp_minr, une_rt_m, namq_10_gdp), processed by
  iCanDoBetter. Reuse authorised by Commission Decision 2011/833/EU.

Event texts shown in the game are our own; headlines and titles link back to their sources.
