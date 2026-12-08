# Drafting is driven by status alone

Admin panels and other code an app doesn't own save models through ordinary `create!` and `update!` calls. Publisher therefore decides from the saved status alone, inside its `creating` and `updating` model hooks, whether a save writes the live values or the draft. Saving with an unpublished status moves every changed draftable field into the draft and restores its live value. Saving with the published status applies the draft and marks the model as published at least once.

```rust
article.update(update! { title: "New title", status: Status::Draft }).await?;
```

That call leaves the live `title` untouched and puts `"New title"` in the draft. The same call with `Status::Published` writes it live.

## Considered Options

- **An explicit working-copy API** (`article.draft().update(..)`): rejected. Every save site would have to know about publisher, and saves from admin panels would silently write live content.
