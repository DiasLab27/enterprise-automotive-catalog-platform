# Catalogue Publication

## Goal

A reader sees version N or version N+1, never a mixture. The previous version returns in ten minutes or less.

## Mechanism

```mermaid
sequenceDiagram
  autonumber
  participant B as Release build
  participant M as MongoDB
  participant S as S3
  participant G as Gate
  participant P as Pointer
  participant A as Application
  B->>M: Load collections for v42
  B->>S: Write files for v42, then manifest
  G->>M: Counts, samples, query plans
  G->>S: Checksums and manifest
  G->>P: Set v42 if current is v41
  A->>P: Read active version
  A->>M: Read v42 for the session
  Note over M,S: v41 kept for rollback
```

| Element | Rule |
|---|---|
| Manifest | Written last; lists files, sizes, checksums, inputs and counts |
| Pointer | One MongoDB document; its update is atomic |
| Condition | Update succeeds only if the expected previous version is active |
| Durability | Pointer and candidate writes use majority acknowledgement; the pointer is read from the primary or with majority read concern |
| Application | Keeps the same version during a session or paged query, for 30 minutes at most (E5) |
| Rejected version | A session checks the version status every 60 seconds and before an order. A **rejected** status ends the pin at once |
| Partner files | Path contains the version; a small "latest" manifest changes last |
| Rollback | Pointer returns to the previous version, together with its input boundary and compatibility table version |

S3 supports conditional writes, so the partner manifest can also refuse a competing update.

## What atomic means here

The MongoDB pointer changes atomically. The S3 manifest is another system, so both cannot change in one transaction. The application pointer changes first. The partner manifest follows with retry and an alert. Partners may see the new version a few minutes later. This gap is documented, measured and accepted.

## Cache

The version is part of each cache key and file path. A new version uses new keys, so old content does not need a global purge. Only the pointer has a short lifetime, 60 seconds as a starting value (E5).

## Gate

| Check | Blocking |
|---|---|
| Reference cases correct | Yes |
| All relationships refer to existing parts and configurations | Yes |
| Relationship count change over 5 % in a category | Needs approval |
| Added or changed safety-related relationships | Blocked until expert approval |
| Removed safety-related relationships | Published by the urgent path; expert reviews lost coverage afterwards |
| Representative query over its latency limit | Yes |
| Partner file opens and matches checksum | Yes |

## Rollback limits

Rollback restores the platform. It does not recall files already downloaded. The manifest therefore supports a **rejected** status and a corrected version, and partners must check it. For a safety error, partners are also contacted directly.

## Retention

Three versions in MongoDB (current, previous, candidate) and 13 months of manifests and compressed release files in S3 (E5), depending on contracts and cost.
