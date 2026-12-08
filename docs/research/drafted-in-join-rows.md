# `Drafted<T>` in `#[join_row]` structs

Gathered 2026-12-08 for issue #10, against laravel-rust 0.2.0. It follows up §5 of `laravel-rust-capabilities.md`, which left open whether a custom field type such as `Drafted<T>` ([ADR 0003](../adr/0003-drafts-are-read-through-a-drafted-field-type.md)) works inside a join row (F22, F26). Feature ids come from `php-publisher-inventory.md`.

**Path abbreviations.** These are the same as in `laravel-rust-capabilities.md`. All paths are under `~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/`.

| Prefix | Location |
|---|---|
| `docs/` | `laravel-rust-0.2.0/docs/` |
| `lr/` | `laravel-rust-0.2.0/src/` |
| `dbc/` | `laravel-rust-database-0.2.0/src/` |
| `mm/` | `laravel-rust-model-macros-0.2.0/src/` |
| `php/` | plank/publisher at `a55f8a4c`, `src/Concerns/` |

The SQLite prototype is a throwaway crate outside the repo, built against the registry copy of `laravel-rust =0.2.0` with `database-sqlite`. Its findings are marked **(prototype)**. Everything else comes from reading the source.

---

## Direct answers

1. **Does a join-row field decode through `Decode::decode(row, index)` with the whole row visible? Yes.**
   - `#[join_row]` decodes each field with `row.try_get::<FieldType>("<alias>")`.
   - `AnyRow::try_get` resolves the name to a position and calls `T::decode(self, index)` on the whole row.
   - So a `Drafted<T>` join-row field sees every column the query selected: the related model's columns, the join row's other columns, and the eager-load bookkeeping columns. **(prototype)** confirmed this for eager loads, `joined()`, and per-parent-limited eager loads.
2. **What names do the join row's columns have in the row? They're prefixed `laravel_join_<column>`, not `pivot_<column>`.**
   - The related model's columns come first, unprefixed, from `related_table.*`. A pivot `Drafted<T>` that reads the bare `status` or `draft` therefore gets the **related model's** status and draft, not the pivot's.
   - Only the join row's declared fields are selected. The pivot's `draft` is in the row only if the join row declares a `draft` field.
   - The `laravel_join_` prefix is an **undocumented implementation detail**. It's a private constant of the proc macro, and the struct that carries it is `#[doc(hidden)]`.
3. **Can `Drafted<T>` join-row fields be written through `attach`, `sync` and `update_join_row`? Yes, but only by passing a `Drafted<T>` or `&Drafted<T>`, and the value goes to the live column.**
   - The generated setter accepts `impl IntoJoinValue<Drafted<T>>`. The blanket impls cover `Drafted<T>` and `&Drafted<T>` once `Drafted<T>: Into<db::Value>`.
   - A plain `String` or `&str` is rejected at compile time. Publisher can't add that conversion with public API: a generic impl breaks the orphan rule (E0210), and a concrete impl must define the `#[doc(hidden)]` method `IntoJoinValue::__value`.
   - **Bounds a join-row field type needs:**
     - To declare and read it: `Decode + Clone + Debug + Serialize + Send + Sync + 'static`.
     - To write it: `From<Drafted<T>> for Value<'_>` and `From<&Drafted<T>> for Value<'_>`.
     - To write `None` to an `Option<Drafted<T>>` column: `Nullable`.
     - `FillValue` isn't involved: join rows don't go through `create!` or `update!`.
4. **Can `JoinValues` carry a JSON path such as `draft->title`? Not through public API, which confirms capability §5.**
   - `JoinValues` has no public setter. The generated per-column setters write the field's column name, and `Fill` sets typed `Column` constants.
   - **One undocumented loophole:** a join-row field marked `#[column("draft->caption")]` gets a setter that writes that JSON path. It works in `update_join_row` and in `sync`'s updates. It fails in `attach` and in `sync`'s inserts ("insert columns can't have JSON paths"), and it silently does nothing when the pivot's `draft` is NULL. **(prototype)** Not recommended.

## Evidence

### Reading: how a join row is hydrated

**The macro decodes each field by name.**
- The macro defines `const PREFIX: &str = "laravel_join_"` (`mm/join_row.rs:11-13`).
- Each column's selected name is `{PREFIX}{column}` (`mm/join_row.rs:68`), and goes into `JoinColumn { name, selected, required }` (`mm/join_row.rs:77-90`).
- Each non-morph field decodes as `#ident: __laravel_row.try_get::<#ty>(#selected)?` (`mm/join_row.rs:91-96`), inside the generated `JoinRow::__from_row` (`mm/join_row.rs:203-205`).
- Morph keys are the exception: they decode through `MorphKey::__decode` (`mm/join_row.rs:97-106`).

**`try_get` passes the whole row to `Decode`.**
- `AnyRow::try_get` resolves a name to an ordinal (`dbc/db/neutral/row.rs:198-203`).
- It rejects NULL unless `T::NULLABLE` (`:205-207`), then calls `T::decode(self, index)` (`:209`), where `self` is the whole `AnyRow`.
- `AnyRow::column_names()` is public and returns every column name in query order (`:234-237`).
- `Decode::decode(row: &AnyRow, index: usize)` is the public trait (`:321-332`). `AnyRow`, `Decode`, `Nullable`, `Value` and `IntoExpr` are re-exported publicly (`lr/db/mod.rs:47-58`).
- The guide says join-row field types "work like model fields" (`docs/model-relationships.md:1055`), so custom `Decode` types are supported there.

**What the row holds.** There are two read paths, and both put the related model's columns first, then the join row's aliases.
- **`ManyToMany::joined()`:**
  - `JoinedQuery::rows()` starts from `model_rows()` and appends `JoinItem::__select` (`dbc/model/join_row.rs:746-751`).
  - `Decoded` builds `N::from_row(row)` and `J::__from_row(row)` from the same row (`:754-765`).
- **Eager loads (`with`, `load`):**
  - `related_rows` appends `laravel_through_key`, then `J::__select` (`dbc/model/relation.rs:2282-2284`; the constant is at `:33`).
  - `Related` decodes the key, the model and the join row from one row (`:2345-2350`).
  - A per-parent `limit` or `offset` wraps the query and adds `laravel_row` (`:2318-2333`). The column names survive the wrap. **(prototype)**
- **`model_rows()`** puts `"{related_table}".*` first, qualified so a joined table can't shadow the model's own columns (`dbc/model/query.rs:492-515`).
- **`__select`** adds `col("{J::TABLE}.{column}").alias(column.selected)` for each declared column only (`dbc/model/join_row.rs:238-244`).
- **No other path decodes a join row.** Relation creates put no join row (`dbc/model/relation.rs:2181-2190`), and `ManyToMany::query()` returns bare models (`dbc/model/many_to_many.rs:103-105`).

**Observed row (prototype, eager load of `Post::media` with join row `PostMedia { caption: Drafted<String>, draft, has_been_published, should_delete }`):**

```
["id", "name", "status", "draft", "laravel_through_key",
 "laravel_join_caption", "laravel_join_draft",
 "laravel_join_has_been_published", "laravel_join_should_delete"]
```

`joined().get()` gives the same row without `laravel_through_key`, and a limited eager load adds `laravel_row` at the end.

**Public status of the alias.**
- `JoinColumn` (with `selected`) is `#[doc(hidden)]` (`dbc/model/join_row.rs:99-109`).
- `JoinRow::__COLUMNS` and `__from_row` are hidden (`:86-96`).
- `JoinColumn` and `JoinItem` sit in `lr`'s `#[doc(hidden)]` re-export block (`lr/model/mod.rs:41-53`).
- No guide or rustdoc mentions `laravel_join_` (searched `docs/` and `lr/`).

**Prototype result.** A `Drafted<T>` that finds its draft column without hard-coding the prefix works for both models and join rows:
- **The rule:** find the longest `p` such that `{p}draft` is in `column_names()` and the field's own name starts with `p`, then look up the key `own_name[p.len()..]`.
- **For the related `Media.name`:** `p = ""`, so it reads `draft`, the model's own draft.
- **For `PostMedia.caption`:** `p = "laravel_join_"`, so it reads `laravel_join_draft`, the pivot's draft.
- **The overlays:**
  - With draft mode on, `caption` became the pivot draft's value, and `Media.name` became the media draft's value.
  - With draft mode off, both kept their live values.
- **The collision is real.** The related media's draft also held a `caption` key. A naive pivot `Drafted` that reads the bare `draft` would have returned the media's value.
- **If the join row doesn't declare `draft`,** the rule falls back to `p = ""` and looks up the key `laravel_join_caption`. That key can't exist in the model's draft, so the field keeps its live value instead of picking up the wrong draft.

### Writing: `attach`, `sync`, `update_join_row`

**Setters take `impl IntoJoinValue<T>`.**
- The generated setter is `fn caption(self, value: impl IntoJoinValue<Drafted<String>>) -> Self` with body `self.0.__with("caption", value.__value())` (`mm/join_row.rs:181-189`).
- **`IntoJoinValue` itself:**
  - It's public, but its only method `__value` is `#[doc(hidden)]` with no default (`dbc/model/join_row.rs:476-479`).
  - Its blanket impls are `T` and `&T` for `T: IntoExpr`, plus the `Option` forms (`:481-503`).
  - Its extra impls cover `&str` for `String` and `ZonedDateTime` for `Timestamp` (`:505-539`).
- `IntoExpr` holds for every `T: Into<Value<'a>>` (`dbc/db/builder/expr.rs:1556-1565`).
- `From<Option<T>> for Value` needs `T: Nullable` (`dbc/db/neutral/value.rs:464-470`, trait at `:517-520`).

**Prototype result.**
- `attach` with `Drafted("attached live")` compiled and ran, and so did `sync` with `&Drafted(..)` and `update_join_row` with `Drafted(..)`. Each wrote the inner value to the live `caption` column.
- The join row's typed `draft` field accepted `Json(json!({..}))` and wrote the whole JSON document.
- `PostMedia::values().caption("plain")` and `.caption(String::from(..))` failed with "a `&str` can't fill a `Drafted<String>` column".
- A generic `impl<T: IntoExpr> IntoJoinValue<Drafted<T>> for T` in the crate that owns `Drafted` fails with E0210.
- A concrete `impl IntoJoinValue<Drafted<String>> for &str` compiles, but only by defining the hidden `__value`, which [ADR 0005](../adr/0005-documented-public-laravel-rust-api-only.md) rules out.

**Minimum bounds (prototype).**
- A join row whose field type had only `Decode` and derived `Clone, Debug, Serialize` compiled. It was used in a `BelongsToMany<_, J>` relation, with no `Value` conversions.
- `#[join_row]` derives `Clone, Debug, Serialize` on the struct (`mm/model.rs:1410-1415`), and `JoinRow: Clone + Send + Sync + 'static` (`dbc/model/join_row.rs:82`).
- The `Value` conversions are needed only when a write passes the field's type.

**Where writes go.**
- `attach` inserts `Values` (`dbc/model/many_to_many.rs:180-210`). The parent key, related key and morph column are merged into each row (`:467-479`).
- `sync` deletes rows that are no longer wanted, inserts new ones, and runs `update(values)` on kept rows that were given values (`:280-300`, `:405-440`).
- `update_join_row` runs `update(values)` (`:349-366`).
- All of them are builder writes, so no hooks or events run (capability §5).
- Join rows have no `save`: `Joined` is a plain struct (`dbc/model/join_row.rs:135-142`). Every write passes values explicitly.

### JSON paths in join-row values

**`JoinValues` has no public setter.**
- `JoinValues` holds a private `Values`, and its methods `__new`, `__with`, `__set` and `__sometimes` are all `#[doc(hidden)]` (`dbc/model/join_row.rs:268-304`). `into_values` is `pub(super)` (`:306-308`).
- **The only public ways in:**
  - The generated `XValues` builder, through `From<XValues> for JoinValues<X>` (`mm/join_row.rs:243-247`).
  - `joined!`, which expands to that builder (`dbc/model/join_row.rs:445-464`).
- The `Fill` derive fills a join row through the hidden `__set` / `__sometimes` with typed `Column` constants (`mm/fill.rs:28-35`).

**The `#[column("..")]` loophole.**
- `#[column("..")]` takes any string literal without validation (`mm/model.rs:1007-1045`). The setter writes that literal (`mm/join_row.rs:186`), and `Values::set` parses `->` as a JSON path (`dbc/db/builder/expr.rs:2047-2053`).
- **What the prototype showed for `#[column("draft->caption")] pub draft_caption: Option<String>`:**
  - `update_join_row` → `Ok(1)`, and the JSON key was updated when `draft` was non-NULL.
  - On a row whose `draft` was NULL → `Ok(1)`, but `draft` stayed NULL. `json_set(NULL, ..)` is NULL: SQLite, MySQL and MariaDB compile to `json_set(col, ..)`, Postgres to `jsonb_set(col::jsonb, ..)` (`dbc/db/builder/compile.rs:1168-1224`). The guide says "The parent key along the path must already exist" (`docs/queries.md:858`).
  - `attach` → `Err("insert columns can't have JSON paths")` (`dbc/db/builder/compile.rs:1237-1247`, `:1497-1499`).
  - Reading it back through `joined()` worked on SQLite (alias `laravel_join_draft->caption`).
- The `JoinRow` rustdoc describes `#[column("..")]` only as reading "a field from a column with another name" (`dbc/model/join_row.rs:65-66`), and the guide says it works "like model fields" (`docs/model-relationships.md:1055`). A JSON path there is off-label.

### PHP behaviour being ported

- **F22, the standard pivot:**
  - `aliasedPivotColumns` always selects the pivot draft as `pivot_<draft>` (`php/HasPublishablePivot.php:34-46`).
  - `newExistingPivot` merges the decoded draft over the pivot attributes when `Publisher::draftContentAllowed()` (draft mode) and the draft is non-empty (`:53-95`).
  - No status is consulted, neither the pivot's nor the parent's.
- **F26, a custom pivot (`HasPublishablePivotAttributes`):** on `retrieved`, if draft mode is on and the draft is non-empty, each draft key overwrites the attribute and is synced as original (`php/HasPublishablePivotAttributes.php:20-52`).
- **F19, `updateExistingPivot` while the parent is unpublished:** it reads the current draft, merges the new attributes, and writes the whole JSON back (`php/HasPublishablePivot.php:851-893`). It doesn't use JSON-path updates.

## Implications for publisher's pivot design

**F22 and F26 become one mechanism.**
- In laravel-rust, every pivot with readable columns is a `#[join_row]`. `BelongsToMany<N>` without one reads no pivot columns at all (`dbc/model/join_row.rs:203-228`), so it has nothing to overlay.
- PHP's split between the standard pivot (F22) and the custom pivot (F26) collapses into "`Drafted<T>` fields in the join row".
- The overlay happens inside hydration on every read path (eager load, `load`, `joined()`, pagination, cursor), so it stays transparent like the model seam.

**A pivot `Drafted<T>` needs a different rule from a model's.**
- **The model rule:** draft mode on and the row's status unpublished ([ADR 0003](../adr/0003-drafts-are-read-through-a-drafted-field-type.md)).
- **The pivot rule:** draft mode on and the pivot draft has the key (PHP F22/F26).
- Pivot tables have no `status`, and the bare `status` in the row is the related model's. Any rule must read pivot state (`has_been_published`, `should_delete`, `draft`) from the join row's aliases, never from bare names.

**The join row must declare `draft`.**
- Publisher can't add a column to the selection: `JoinItem::__select` and `JoinRow::__COLUMNS` are hidden.
- So the app's join row must have a `draft: Option<Json<..>>` field. The pivot-state fields are needed too, when publisher reads them.
- Publisher's macro or a typed check should enforce this, as `Publishable`'s column constants do for models.

**Finding the pivot draft column relies on undocumented behaviour.** There are three routes, for the maintainer to choose under ADR 0005 / port rules:
1. **Hard-code `laravel_join_`.** A pivot-specific `Drafted` reads `laravel_join_<draft>`. This is simplest, but it couples to a private constant.
2. **Prefix-agnostic sibling lookup (prototyped).** A single `Drafted<T>` serves models and join rows by matching `{p}draft` against its own alias.
   - It relies only on "a join row's columns share one alias prefix", which is still undocumented.
   - It degrades to the live value, never to the wrong draft, if the join row lacks `draft`.
   - A SQLite test on the alias shape would catch an upstream change.
3. **Explicit overlay, public-only.** Join rows hold plain `T`, and publisher offers `publisher::pivot_attributes(&joined)` or returns overlaid rows from its own API.
   - It isn't transparent: app code that reads `post.media[i].join` directly sees live values.

An upstream ask that would make routes 1 and 2 public: document the join-row alias, or pass the bare column name to `Decode` (for example a public `JoinColumn` accessor).

**Writes stay in publisher's API (F19, F20).**
- The native `attach`, `sync` and `update_join_row` write `Drafted` values to live columns. That's right while the parent is published and wrong while it's unpublished.
- As capability §5 already planned, writes while unpublished go through publisher. Two ways to write the draft:
  - **Whole-document replace (preferred).** Read the current pivot `draft`, merge, and write the full JSON back, as PHP does (`php/HasPublishablePivot.php:874-881`).
    - It can use `db::table(spec.table)` with `Values`.
    - It can also use the native `update_join_row` with the typed `draft` setter. A macro expanding in the app crate can call `J::values().draft(..)`, which is public and generated, and that also keeps the relation's `filter` scoping.
  - **JSON-path writes** (`Values::set("draft->col", ..)` through `db::table`). These need `draft` to be non-NULL first, which inserts and backfills must guarantee (`docs/queries.md:858`). Don't use the `#[column("draft->x")]` loophole.
- The ergonomic cost: native typed writes of a `Drafted<T>` pivot column need `Drafted::from(value)` at the call site. A bare `T` or `&str` can't be accepted without a hidden-item impl.

**A round trip writes draft values live.** It's the pivot version of ADR 0003's open consequence.
- A `Joined` loaded in draft mode holds draft values in `join.<field>`.
- Passing `&joined.join.caption` back into `update_join_row` writes the draft value into the live column. **(prototype: writes pass the held value straight through)**
- The risk is lower than for models, because join rows have no `save` or `update!` path. It still belongs in the rustdoc for pivot `Drafted` fields.

**F23 is unaffected by this finding.**
- Draft-aware pivot conditions still use untyped `col("{table}.draft->col")` (capability §4/§5).
- Typed comparisons on a `Column<J, Drafted<T>>` need `ComparableTo<Drafted<T>>`. It's public, and its hidden `__typed` has a default (`dbc/model/column.rs:612-651`), but that wasn't prototyped here.

## Unverified

- **Only SQLite was run.**
  - MySQL, MariaDB and Postgres weren't exercised. That covers alias quoting (including the `#[column("draft->x")]` alias) and decoding a `Json` column under an alias.
  - On Postgres, aliases over 63 bytes are truncated. A `laravel_join_` alias leaves 50 bytes for the column name. This is an inference from Postgres's identifier limit, not tested.
- **Morph join rows** (`#[morph_to_many]` with a `MorphKey` field) use the same `try_get(selected)` path for non-morph fields (`mm/join_row.rs:91-96`), but no morph relation was prototyped.
- **`ComparableTo<Drafted<T>>` impls** for typed pivot filters weren't compiled.
- **Alias stability across 0.2.x patch releases** is unknown. The prefix has no stability promise.
