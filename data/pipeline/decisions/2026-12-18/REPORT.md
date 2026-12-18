# Haiku classification: sample report

Candidates: 5. accepted: 2, needs_review: 0, no_evidence: 0, duplicate: 0, rejected: 3.
Quotes checked against evidence: 34/34 found verbatim.

## Regex status vs Haiku verdict

| Regex \ Haiku | accepted | needs_review | no_evidence | duplicate | rejected |
|---|---|---|---|---|---|
| verified | 0 | 0 | 0 | 0 | 2 |
| weak | 2 | 0 | 0 | 0 | 1 |
| rejected | 0 | 0 | 0 | 0 | 0 |

## Decisions

| Verdict | Name | Country | Regex guess | Haiku category | Scope | Conf. | Pages | What is unusual / reason | Dropped quotes |
|---|---|---|---|---|---|---|---|---|---|
| accepted | Big Bay Point Lighthouse | United States | lighthouse-hotels (weak) | lighthouse-hotels | whole_property | 0.85 | 2 | Bed and breakfast in a converted lighthouse keeper's building with an adjoining 60-foot tower; guests have access to the lighthouse tower |  |
| accepted | Heceta Lighthouse Bed & Breakfast | United States | lighthouse-hotels (weak) | lighthouse-hotels | whole_property | 0.9 | 3 | Bed and breakfast in a historic lightkeeper's cottage beside the Heceta Head lighthouse; rooms are inside the keeper's home |  |
| rejected | Sand Castle Villa | Anguilla | castle-hotels (weak) | – | name_only | 0.4 | 4 | The category castle-hotels is a false positive: 'Sandcastle' is a name for a beachfront villa estate on Anguilla with no castle building or castle feature in the evidence, so category is null and niche_scope name_only; no reviewer question was raised. |  |
| rejected | Castle Camping | Greece | castle-hotels (verified) | – | name_only | 0.3 | 1 | The castle-hotels queue is a false positive: this is a campsite near a Venetian castle, not a stay inside or on a castle, and the site has no castle-hotel feature; the site is dated 2019 with no current status, so operating_status is unknown. |  |
| rejected | New Castle Motor Lodge | New Zealand | castle-hotels (verified) | – | name_only | 0.4 | 2 | The castle-hotels queue is a false positive: this is an ordinary motel in Rotorua with no castle or other niche feature, so category is null and niche_scope name_only. |  |
