# Haiku classification: sample report

Candidates: 6. accepted: 0, needs_review: 1, no_evidence: 0, duplicate: 0, rejected: 5.
Quotes checked against evidence: 9/9 found verbatim.

## Regex status vs Haiku verdict

| Regex \ Haiku | accepted | needs_review | no_evidence | duplicate | rejected |
|---|---|---|---|---|---|
| verified | 0 | 1 | 0 | 0 | 1 |
| weak | 0 | 0 | 0 | 0 | 4 |
| rejected | 0 | 0 | 0 | 0 | 0 |

## Decisions

| Verdict | Name | Country | Regex guess | Haiku category | Scope | Conf. | Pages | What is unusual / reason | Dropped quotes |
|---|---|---|---|---|---|---|---|---|---|
| needs_review | Divan jungle lodge | Costa Rica | jungle-lodges (verified) | jungle-lodges | whole_property | 0.7 | 2 | Lodge set in rainforest near Arenal Volcano, La Fortuna |  |
| rejected | The Jungle Containers | Costa Rica | jungle-lodges (verified) | – | name_only | 0.5 | 3 | The name suggests a jungle lodge, but the site describes air-conditioned rooms in central Quepos and explicitly says guests should not imagine a metal container in the jungle, so it does not fit jungle-lodges. |  |
| rejected | Southcliff Holiday Apartments | United Kingdom | cliffside-hotels (weak) | – | name_only | 0.1 | 1 | The website returned an unrelated casino review page, so there is no evidence about the property; the cliff idea comes only from the name, and is_lodging rests on the OSM guest_house tag alone. |  |
| rejected | The Ratcliffe Guest House | United Kingdom | cliffside-hotels (weak) | – | unclear | 0.1 | 1 | The website returned an unrelated casino review page instead of the guest house, so there is no evidence of any cliff-based units; rejected, and is_lodging rests on the OSM guest_house tag alone. |  |
| rejected | Barceló Fuerteventural Castillo | Spain | castle-hotels (weak) | – | name_only | 0.5 | 4 | A chain beach hotel with 'Castillo' in its name; the evidence describes no castle, fortress or palace building, so the castle-name false-positive rule applies and it is rejected. |  |
| rejected | The Norcliffe Hotel | United Kingdom | cliffside-hotels (weak) | – | unclear | 0.1 | 1 | The only page is a domain-for-sale listing for norcliffehotel.co.uk rather than the hotel, so there is no evidence of its units; rejected, and is_lodging rests on the OSM hotel tag alone. |  |
