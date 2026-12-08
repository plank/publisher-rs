# Draftable fields are registered through a typed builder

PHP publisher drafts every attribute that isn't excluded, by reading the model's attribute array. A Rust model is a struct with no attribute array, and `#[model]` gives each field a typed `Column` constant. Each publishable model therefore lists its draftable fields in `Publishable::draftable()`, pairing each column with a field accessor:

```rust
fn draftable() -> Draftable<Self> {
    Draftable::new()
        .column(Article::title, |article| &mut article.title)
        .column(Article::body, |article| &mut article.body)
}
```

The builder erases each field's type behind a private trait object. Publisher can then stash and apply any field through `serde_json` without knowing its concrete type. Accessors are plain `fn` pointers, so only non-capturing closures are accepted.

## Consequences

- Drafting is opt-in per field, the inverse of PHP's opt-out `excludedFromDraft()`. The F3 exclusion rules become rules about which columns may be registered.
- A future derive macro may generate this builder call, but the builder stays the public seam.
