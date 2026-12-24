# Haiku classification: sample report

Candidates: 3. accepted: 1, needs_review: 1, no_evidence: 0, duplicate: 0, rejected: 1.
Quotes checked against evidence: 19/19 found verbatim.

## Regex status vs Haiku verdict

| Regex \ Haiku | accepted | needs_review | no_evidence | duplicate | rejected |
|---|---|---|---|---|---|
| verified | 1 | 0 | 0 | 0 | 0 |
| weak | 0 | 1 | 0 | 0 | 1 |
| rejected | 0 | 0 | 0 | 0 | 0 |

## Decisions

| Verdict | Name | Country | Regex guess | Haiku category | Scope | Conf. | Pages | What is unusual / reason | Dropped quotes |
|---|---|---|---|---|---|---|---|---|---|
| accepted | Holiday Cave Hotel | Turkey | cave-hotels (verified) | cave-hotels | whole_property | 0.8 | 1 | Cave hotel in Göreme, Cappadocia; the site calls the property a cave hotel, but the fetched home page does not describe how rooms are built |  |
| needs_review | Treehouse Family | Czechia | treehouse-hotels (weak) | treehouse-hotels | whole_property | 0.65 | 1 | Treehouse ('dům na stromě', house on a tree) among forest trees; the evidence does not say whether it is built around a trunk or on stilts/pillars, and it has more than one floor |  |
| rejected | Ivory Castle Boutique Hotel | Uganda | castle-hotels (weak) | castle-hotels | name_only | 0.2 | 1 | The only page fetched is a default web server test page with no property content, so the name 'Ivory Castle' is the only castle signal and nothing shows rooms in or near a castle; not accepted. No reviewer question was set. |  |
