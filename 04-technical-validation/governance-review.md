# Governance Review

## Ownership

| Asset | Owner | Decides |
|---|---|---|
| Vehicle reference | Reference manager | Configuration definition, new market |
| Fitment rules | Fitment lead | Meaning, exclusions, safety class |
| Supplier data | Supplier manager with supplier | Contract, corrections, rights |
| Compatibility logic | Catalogue engineering | Algorithm |
| Release | Product owner | Limits and publication |
| Platform | Data platform | Access and operation |

## Contract by supplier

Part identity, required attributes, units, meaning of empty values, rule format, version, delivery schedule, control totals, permitted channels, contact and support time.

The meaning of empty values is the most valuable line. It can create or remove thousands of false relationships.

## Lineage and explanation

Each relationship stores rule identifier, rule version, supplier delivery and run. The question "why does this part fit?" is answered by data, without reading logs.

## Reference cases

Start with about 300 cases (E5) selected by experts: universal part, engine exclusion, production-month limit, replacement part, unknown value, same number at two suppliers and safety-related position. A corrected production error always adds one case.

## Quality indicators for Product and Business

Coverage by category, unknown-value rate by supplier, rejected rows, relationship changes, age of last accepted delivery, and returns linked to wrong fitment if that information is available.

## Classification and retention

| Class | Example | Rule |
|---|---|---|
| Partner-public | Fitment allowed for export | By contract |
| Confidential | Purchase price, terms | Outside common tables |
| Personal | Vehicle number, customer | Excluded from this platform |

Retention follows contracts and product liability advice. The proposed 13 months for releases is a technical starting point, not legal advice.

## Regulation

No specific regulation was given. The platform holds little personal data by design. Product safety, competition rules on vehicle information and database rights need legal review.
