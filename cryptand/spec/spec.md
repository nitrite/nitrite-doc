---
label: Introduction
icon: book
description: 'The Cryptand File Format (CFF) v1.0 — the normative, byte-level contract that every Nitrite SDK implements to read and write a shared .cryptand file.'
order: 5
---

# The Cryptand File Format — CFF v1.0

This is the **normative** specification of the Cryptand File Format. It is the
contract: an SDK in any language reaches a `.cryptand` file by implementing this
document and nothing else. Where a reference implementation and this
specification disagree, **the specification wins**.

## How to read it

The chapters are cumulative. Read them in order the first time.

| # | chapter | what it defines |
|---|---|---|
| [00](00-conventions.md) | Conventions | Requirement language, byte order, primitives, varints, checksums, and the rule for what may be normative |
| [01](01-container.md) | Container | The file: superblocks, page headers, page types, the open procedure, device profiles |
| [02](02-value-encoding.md) | Value Encoding (CVE) | The self-describing value model — one tag per type, documents, name dictionaries, the logical value order |
| [03](03-key-encoding.md) | Key Encoding (CKE) | Order-preserving keys, where `memcmp` *is* the logical order — numbers, strings, temporal, composite |
| [04](04-segments.md) | Segments, Levels & Value Log | The LSM engine's durable structures: immutable segments, the level layout, the two-tier value log, filters, cursors, range deletes, TTL, compaction |
| [05](05-catalog.md) | Catalog & Logical Model | Tree descriptors, the reserved trees, the catalog scan that replaces per-SDK registries, attributes |
| [06](06-indexes.md) | Secondary Indexes | Unique, non-unique and compound index entry layout and maintenance |
| [07](07-fulltext.md) | Full-text Index | The `cryptand.std.v1` analyzer (NFKC, UAX #29, case folding, Porter2), the term dictionary, postings blocks |
| [08](08-spatial.md) | Spatial Index | ISO WKB geometry, exact predicates, the in-container R-tree |
| [09](09-vector.md) | Vector Index | Flat vector regions, the adjacency graph, the search contract (the algorithm is *not* specified; the layout is) |
| [10](10-transactions.md) | Sequencing, Commit & Recovery | The seq clock, the concurrent commit protocol, group commit, isolation levels, durability reporting, recovery |
| [11](11-conformance.md) | Conformance & Feature Flags | The five conformance levels, feature bits, reduced write profiles, safe degradation, the mandatory tests |
| [12](12-profiles.md) | Device Profiles | The four profiles and every constant each one sets |
| [13](13-operations.md) | Backup, Repair & Observability | Checkpoints, full/incremental backup, verification, repair, corruption containment, the required metrics, multi-process readers |
| [14](14-security.md) | Security | The threat model, XChaCha20-Poly1305 over pages and records, Argon2id, keyslots, the nonce discipline, the superblock MAC, reader hardening |

## What is and is not normative

A normative requirement in these documents **must be satisfiable by any language
with the primitives of chapter 00**. The line is not "no algorithms" — it is
*what the requirement constrains*:

- **the bytes** — normative, fully specified, named to the parameter (CKE, CVE,
  CFH-64, CRC-32C, XChaCha20-Poly1305, Argon2id, HKDF-SHA256, every layout);
- **the host runtime** (thread counts, flush primitives, memory budgets) — a
  *declared capability*, never a bare MUST;
- **why a rule exists** — non-normative.

Naming an algorithm is the opposite of a language dependency: a format that said
"use a memory-hard KDF" instead of Argon2id with its parameters would have two
SDKs derive different keys from one password and neither able to open the
other's file.

## Conformance in one paragraph

An implementation declares the highest [level](11-conformance.md) it fully
implements (0–4, cumulative) and passes the shared conformance vectors for that
level. Every level also requires the operational surface of chapter 13 and the
reader hardening of chapter 14 §9. Encryption is a feature bit, not a level — an
SDK either implements it or refuses encrypted files, and both are conforming.
Every Nitrite SDK must be at least Level 1.
