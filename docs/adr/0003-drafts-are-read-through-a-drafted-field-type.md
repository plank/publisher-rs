# Drafts are read through a `Drafted<T>` field type

PHP publisher overlays the draft on retrieval. laravel-rust 0.2 has no retrieved hook and no accessors, and `#[model]` always generates `FromRow`. The one hydration seam is `Decode::decode(row, index)`, which can see the whole row. A draftable field is declared as `Drafted<T>`. Its `Decode` impl reads the live column, and when draft mode is on and the row's status is unpublished, it returns that field's value from the row's `draft` column instead.

```rust
#[model]
pub struct Article {
    pub id: u64,
    pub title: Drafted<String>,
    pub status: Status,
    pub draft: Option<Json<Attributes>>,
    pub has_been_published: bool,
}
```

Publisher's own columns (`status`, `draft`, `has_been_published`, `should_delete`) can never be `Drafted`. `Publishable`'s typed column constants make that a compile error, and `Draftable::column` accepts only `Drafted` columns.

## Considered Options

- **A publisher-specific loader** (`Article::with_drafts()`): rejected because route binding, eager loads and admin panels would bypass it.
- **Overriding hydration with a `[patch]` of `#[model]`**: rejected under the public-API rule ([ADR 0005](0005-documented-public-laravel-rust-api-only.md)).

## Consequences

- The marker is explicit at each field, which also documents which fields are draftable.
- Saving a model that was loaded with drafts must not write draft values into live columns. That write round trip isn't proven yet.
