# MongoDB Optimisation

Hosting, version, indexes and queries are unknown. The method starts with evidence: slow-query log, index use, working-set size and document-size distribution.

## Two roles that must not be mixed

| Role | Need | Design |
|---|---|---|
| Source | Protect operational transactions | Read from a secondary, bounded connections, narrow projection |
| Serving | Fast catalogue lookups | Read-optimised versioned collections |

## Document design

| Access path | Collection | Shape |
|---|---|---|
| Part detail | Part | One document per part, limited embedded attributes |
| "Which vehicles fit this part?" | Part fitment | Grouped by part, make and model group |
| "Which parts fit this vehicle?" | Vehicle parts | Grouped by configuration and category, in pages |
| Active version | Control | One small document |

A single array containing every vehicle of a part is attractive but dangerous. It grows without limit, each update rewrites a large document, and MongoDB limits a document to 16 MB. Groups with a maximum size, for example 500 items (E5), keep growth controlled.

The two access paths duplicate relationships. This is a deliberate trade: more storage and write work for simple reads. A path without a real screen or partner is removed.

## Indexes

| Query | Index order |
|---|---|
| Parts for a configuration and category | Configuration, category, page |
| Fitment of a part | Part, make group |
| Part search by number | Normalised number, supplier |

Equality fields come first, then sorting, then ranges. Each index slows publication. Before adding one, compare its use with its write cost. Remove an index only after observing a complete business cycle.

## Extraction pattern

| Pattern | Good for | Limit |
|---|---|---|
| Full read from a secondary | Initial load, small collections | Long read; consistency across collections |
| Indexed modification date | MVP increments | Misses deletes; relies on correct dates |
| Change stream | Frequent changes and deletes | Replica set; must resume before the log expires |
| Managed migration service | Self-hosted sources | Documentation states that MongoDB Atlas is not a supported source |

Two collections read at different moments may disagree. The boundary time is recorded, orphan references are checked, and a second short catch-up corrects late rows. If strict consistency is required, a snapshot export must be tested.

## Load into a new version

1. Create collections with the version in their name.
2. Load in unordered batches with a controlled speed.
3. Build indexes before or after load according to the test.
4. Check counts, samples and query plans.
5. Warm important queries.
6. Switch the pointer.
7. Keep the previous version for rollback, then delete it.

Disk must hold **three** versions (current, previous and candidate), each with both access paths, plus index-building space. This is a capacity requirement to size before the first release.
