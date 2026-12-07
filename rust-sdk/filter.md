---
description: 'How to query Nitrite collections and repositories in Rust with the fluent field() filter DSL, covering equality, comparison, range and combined filters.'
label: Filters
icon: filter
order: 15
---

The Rust SDK exposes a fluent filter DSL through `field("...")`. Filters can be combined, negated, and reused across collections and repositories.

## Equality and comparison filters

Start with `field(name)` and finish with a comparison operator.

```rust
use nitrite::filter::field;

let by_name = field("name").eq("Alice");
let not_deleted = field("deleted").ne(true);
let adults = field("age").gte(18);
let seniors = field("age").gt(64);
let before_cutoff = field("score").lt(50);
let at_most = field("priority").lte(3);
```

## Range filters

Nitrite provides three range helpers depending on how explicit you want the bound rules to be.

```rust
use nitrite::filter::field;

let inclusive = field("age").between_optional_inclusive(18, 65);
let same_rule = field("age").between_inclusive(18, 65, true);
let custom = field("price").between(10, 20, true, false);
```

On indexed fields in the current 0.4 line, bounded ranges such as `between(...)` and paired `gte(...)`/`lte(...)` filters use bounded index scans instead of a broad one-sided scan plus a post-filter.

Range results are also **exact** across every comparable type. Since `0.4.0` the persistent (Fjall) store encodes keys so byte order matches value order, so integer and floating-point ranges — including negative and large values such as nanosecond timestamps — return precisely the matching set. (Earlier releases could mis-order numeric keys on disk, for example returning the wrong rows for `field("seq").between(100, 199, true, true)`.)

## Text, regex, and array filters

Core filters cover substring matching, regex matching, membership, and array element matching.

```rust
use nitrite::filter::field;

let contains = field("address").text("street");
let contains_ignore_case = field("address").text_case_insensitive("main street");
let regex = field("email").text_regex(".*@example\\.com$");
let roles = field("role").in_array(vec!["admin", "editor"]);
let excluded = field("status").not_in_array(vec!["archived", "deleted"]);
let matching_tags = field("tags").elem_match(field("name").eq("database"));
```

## Field presence

`exists()` matches the documents which have the field at all, irrespective of the value stored in it.

```rust
use nitrite::filter::field;

let has_nickname = field("nickname").exists();
let no_nickname = field("nickname").exists().not();
```

A field explicitly set to `Value::Null` is present, so it matches. This is the distinction no other filter can express: both `eq(Value::Null)` and `ne(Value::Null)` treat a missing field and a field holding null as the same thing, so "has this document been given a value for this field at all" is not answerable with them.

Embedded fields are addressed by their dotted path, the same way document field lookup resolves them.

```rust
let has_city = field("address.city").exists();
```

This filter always runs as a collection scan and is never elected for an index scan. A missing field and a field holding null are stored under the same null key in an index, so an index scan could not tell them apart and would disagree with a collection scan.

## Logical composition

You can compose filters either as methods on `Filter` or with the top-level helpers.

```rust
use nitrite::filter::{all, and, field, not, or};

let active_adults = field("active")
    .eq(true)
    .and(field("age").gte(18));

let privileged = or(vec![
    field("role").eq("admin"),
    field("role").eq("moderator"),
]);

let visible = and(vec![active_adults, not(field("deleted").eq(true)), privileged]);
let everything = all();
```

An `or` is a set union. A document which satisfies more than one of the combined filters is still returned once. (Before `0.7.0` such a document could be returned once per branch it matched.)

## Match by document ID

If you already have a `NitriteId`, you can query directly by internal document identifier.

```rust
use nitrite::collection::NitriteId;
use nitrite::filter::by_id;

let id = NitriteId::new();
let filter = by_id(id);
```

This is mostly useful in collection-level workflows. Repository-level code usually prefers `get_by_id()` or `update_by_nitrite_id()`.

## Using filters with collections and repositories

The same `Filter` values work with both collection and repository query APIs.

```rust
use nitrite::filter::field;

let filter = field("name").eq("Alice");

let documents = collection.find(filter.clone()).expect("collection query failed");
let users = repository.find(filter).expect("repository query failed");
```

## Specialized filters from modules

The core filter module covers general document queries. Optional modules add dedicated fluent APIs for richer index types:

- `nitrite_spatial::spatial_field("location")` for spatial intersections, containment, and nearest-neighbor queries
- `nitrite_tantivy_fts::fts_field("content")` for Tantivy-backed full-text search

Those module-specific filters are documented in [Spatial Module](modules/spatial.md) and [Full-Text Search](modules/full-text-search.md).