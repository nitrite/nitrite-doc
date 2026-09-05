---
icon: package
label: Overview
description: 'Cryptand is a cross-language, encrypted storage engine and on-disk file format for Nitrite. One .cryptand file is readable and writable by every Nitrite SDK — Java, Flutter and Rust — with no export step, no conversion, and no loss.'
order: 10
---

# Cryptand

**A cross-language storage engine and file format for Nitrite.**

A *cryptand* is a macrobicyclic ligand — a molecular cage that encapsulates an
ion and holds it there. Azacryptands are studied as receptors for small anions,
nitrite among them. The name is about *holding*, not concealing; the format does
encrypt, thoroughly, and that lives in the [Security](spec/14-security.md)
chapter.

## The proposition

> A database file created by `nitrite-java` can be opened, queried, mutated and
> closed by `nitrite-flutter` or `nitrite-rust`, then reopened by `nitrite-java`
> — with no export step, no conversion, no loss, and no corruption. A Nitrite
> SDK written tomorrow in Go, Swift, C# or JavaScript reaches the same file by
> implementing one document: the [specification](spec/).

File extension `.cryptand`; magic `"CRYPTAND"` — exactly 8 ASCII bytes.

The precedent is strong — SQLite, Parquet, Arrow, LMDB and Zstandard are all
byte-level contracts implemented independently in a dozen languages. The four
things that make today's Nitrite files non-portable are all *choices*, not
constraints:

| Blocker today | Fix in Cryptand |
|---|---|
| Values are serialized by a language-specific serializer (Java serialization on MVStore, Kryo on RocksDB, Hive binary on Dart, bincode on Fjall) | One self-describing value encoding, **CVE**, specified byte-for-byte |
| Key order is defined by the host language's comparator and is *not* the byte order the engine scans | One order-preserving key encoding, **CKE**, where `memcmp` *is* the logical order |
| The SDKs disagree on semantics — index type names, numeric key normalization, index entry layout | A normative logical model all SDKs implement, with shared conformance vectors |
| Map names are mangled differently per engine (`\|` → `_P_` for Fjall, base64 for Hive) | Trees are addressed by numeric id; names live in a catalog as plain UTF-8 |

## The engine

A **key-separated, lazily-levelled, immutable-segment store** with no
write-ahead log.

```
  many writer threads → sharded memtables
        │                              │
        │ keys + 16-byte pointers      │ values ≥ vlog_min, written ONCE,
        ▼                              ▼ straight to the device
   L0  [seg][seg][seg][seg]        ┌──────────────────┐
   L1  [seg]…[seg]   TIERED        │   VALUE LOG      │
   L2  [seg]…[seg]   TIERED        │  append-only,    │
   Lmax [seg][seg]   LEVELLED      │  heat-grouped,   │
                     DISJOINT      │  liveness-GC'd   │
                                   └──────────────────┘
                                     compaction NEVER rewrites a value
```

1. **One engine, four device profiles.** `mobile`, `tablet`, `desktop`,
   `server` — a named set of superblock constants that changes how a writer
   behaves and nothing about how a file is read. A file moves between profiles
   by ordinary compaction.
2. **Values are written once and never re-merged.** Everything at or above
   `vlog_min` goes to an append-only value log; the tree holds a 16-byte
   pointer. Compaction rewrites ~6% of the data, not 100%.
3. **There is no write-ahead log.** The value-log record *is* the durability
   record.
4. **Lazy levelling.** Tiered upper levels for cheap writes; a disjoint
   levelled last level for cheap scans and bounded space.
5. **Writers do not share an append stream.** The only global serialization
   point is one `fetch_add`.
6. **Everything is immutable.** Segments are bulk-built and written once, so
   there are no page latches, snapshots are free, and no crash at any
   durability setting can produce an unopenable file.
7. **The on-disk value layout is the memory layout.** Reading one field is a
   binary search and a slice, not a deserialization — and field names live once
   per tree, not once per document.
8. **Clustering is structural, not scheduled.** Surviving values are promoted
   into a cold value-log tier *during last-level compaction, which already runs
   in key order* — so the cold log is key-clustered for free.

The full rationale is in [Design Notes → Architecture](design/architecture.md).

## Security

The realistic attacker on an embedded database has **the file** — a lost phone,
a leaked backup, a forensic image — not a socket. The
[Security](spec/14-security.md) chapter starts with a threat model, says what is
out of scope as plainly as what is in, and specifies the bytes.

| | |
|---|---|
| **Encrypted** | every page payload, every value-log record, every blob and vector chunk — XChaCha20-Poly1305 |
| **Authenticated** | the same, plus the superblock, so `cipher = 0` and a weakened Argon2id cost cannot be forged in |
| **In the clear, deliberately** | page headers and superblocks, so `verify`, repair, containment and incremental backup all run **without the key** |
| **Keys** | a random master key wrapped in up to four keyslots; a password change is one superblock write |
| **Not defended** | an attacker inside the process; rollback to an authentic earlier file; page-count and modification metadata — each stated, with the mitigation that does work |

## Conformance levels

An SDK declares the highest level it fully implements.

| level | name | adds |
|---|---|---|
| **0** | Core | container, CVE, CKE, segments, levels, the value log, cursors, catalog, concurrent commit and recovery, LZ4, CRC-32C |
| **1** | Collections | documents, name dictionaries, unique / non-unique / compound indexes, attributes |
| **2** | Text | full-text search with the `cryptand.std.v1` analyzer |
| **3** | Spatial | WKB and the R-tree |
| **4** | Vector | vector regions and adjacency |

Every level also requires the operational surface (verify, repair, containment,
metrics) and the reader hardening of the Security chapter. **Every Nitrite SDK
must be at least Level 1.** See [Conformance](spec/11-conformance.md).

## Reference implementations

Two complete implementations track the specification and validate each other
through a cross-language round-trip gate — a `.cryptand` file written in one
language, read, verified, mutated and rewritten in the other, and back;
plaintext and encrypted, both directions.

| language | package | level | tests |
|---|---|---|---|
| Dart | [`cryptand`](https://pub.dev/packages/cryptand) on pub.dev | 4 (single-writer) | 561 |
| Rust | [`cryptand`](https://crates.io/crates/cryptand) on crates.io | 4 | 212 |
| Java | planned | — | — |

## Specification

The [specification](spec/) is the contract. It is `CFF v1.0`, fifteen normative
chapters. Where a reference implementation and the spec disagree, the spec wins.
