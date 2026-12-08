# Relationship `filter` evaluation timing in laravel-rust 0.2.0

Gathered 2026-12-08 for [issue #9](https://github.com/plank/publisher-rs/issues/9). It confirms the observation in `laravel-rust-capabilities.md` §5 that a relationship's `filter` is "re-evaluated on every query", and adds what that section left open.

**Path abbreviations.** These are the same as in `laravel-rust-capabilities.md`. All paths are under `~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/`.

| Prefix | Location |
|---|---|
| `docs/` | `laravel-rust-0.2.0/docs/` |
| `lr/` | `laravel-rust-0.2.0/src/` |
| `lr-tests/` | `laravel-rust-0.2.0/tests/` |
| `dbc/` | `laravel-rust-database-0.2.0/src/` |
| `core/` | `laravel-rust-core-0.2.0/src/` |
| `mm/` | `laravel-rust-model-macros-0.2.0/src/` |

---

## Answer

**Yes. The `filter` runs again every time the framework builds a query that goes through the relation, and nothing caches its result.** Eager loads, lazy loads, `load`, `has`, `has_where`, `doesnt_have(_where)`, `exists`, `exists_where`, `count`, `with_count`, many-to-many writes and nested route bindings all call it afresh. A filter function that reads draft mode therefore sees the draft mode in force at that moment.

Four conditions apply:

1. **The filter runs when the query is built, not when its SQL runs.** For some paths these are two different moments:
   - **When the query is built:** `post.rel()`, `has`, `has_where`, `doesnt_have(_where)`, `Rel.exists()`, `exists_where`, `Rel.count()`, `count_where`, nested route bindings, and the `ManyToMany` value that `post.tags()` returns. A `ManyToMany` keeps its condition for as long as the value lives.
   - **When the query runs:** `with`, `load`, `load_missing`, `with_count` and the other aggregates. These run their relation queries inside `.get()` or `.load()`.
2. **One build can call the filter more than once.** A lazy `has_many` query calls it 2 times, and making a `ManyToMany` calls it 3 times. Eager, `has` and `with_count` paths call it once. The function must give the same answer throughout one build.
3. **The filter is a plain synchronous `fn()` with no arguments.** It can't capture variables, can't await, and can't see the parent model. Anything that changes the condition must come from ambient state that it can read synchronously.
4. **The docs don't promise it.** The guide and docs.rs describe `filter` as "a condition that every related row meets", and every example is a constant. Only a private doc comment on an internal type states the design: "It builds its condition each time a query needs it." So the behaviour is deliberate, but it isn't part of the public contract.

**How likely is it to change?** Low, but nothing guarantees it.
- The design is the same in 0.1.0, 0.1.6, 0.2.0 and the unreleased upstream `0.x` head.
- Caching would need extra machinery, because the condition can't be built in the `static` that holds the relation.
- Caching would also break documented uses. For example, a scope or an `is_past()` date condition is computed "when the condition is built".
- On the other hand, no upstream test covers a filter that changes between queries, the item is `#[doc(hidden)]`, and 0.x releases may break anything.

---

## Evidence

### 1. What `filter = expr` expands to

- The attribute parser stores the expression unevaluated, as a `syn::Expr` (`mm/relation.rs:191-192`, `1146-1153`).
- The macro wraps it in a closure with no parameters: `#definition.filter(|| ::laravel::db::IntoCondition::into_condition(#filter))` (`mm/relation.rs:749-751`).
- The resulting `Definition` becomes a `static`: `static #static_name: &'static dyn AnyRelation<..> = &#definition;` (`mm/relation.rs:398-402`).
  - The closure sits in a `static` initialiser, so it can't capture anything. It coerces to a function pointer.
  - The relation methods hand that same `static` to the framework on every call. `post.comments()` expands to `<dyn AnyRelation>::query(STATIC, self)`, and `post.tags()` to `ManyToMany::__new(STATIC, self)` (`mm/relation.rs:403-420`).
- `IntoCondition` is implemented for `Option<C>` (`dbc/db/builder/expr.rs:1435-1439`). A filter function can therefore return `Option<Condition>`, and `None` means "no filter for this query".

### 2. Storage: a function pointer that is called on every use

- `Definition` holds `filter: Option<Filter>` (`dbc/model/relation.rs:1550-1564`; the type is `#[doc(hidden)]` at `:1550`).
- The type alias and its doc comment (`dbc/model/relation.rs:1567-1569`):
  ```rust
  /// A relation's `filter` option, such as `filter = !Post::published_at.is_null()`. It builds its
  /// condition each time a query needs it.
  type Filter = fn() -> Option<Condition>;
  ```
- The builder setter stores the pointer, not a value: `pub const fn filter(mut self, filter: Filter) -> Self` (`dbc/model/relation.rs:1763-1768`).
- The accessor calls the pointer on every use: `fn condition(&self) -> Option<Condition> { self.filter.and_then(|filter| filter()) }` (`dbc/model/relation.rs:2170-2172`).
- **No cache.** The database crate has no `OnceLock`, `LazyLock` or memo near relations. Its only `OnceLock`s are in `dbc/db.rs:516` and `dbc/db/transaction.rs:668, 942`, which are about connections and transactions. Nothing else stores the result of `condition()`, apart from the per-value snapshots described in §4.

### 3. Every path that runs the filter

All relation SQL is built by `joined()`, which starts with `query.filter(self.condition())` (`dbc/model/relation.rs:1831-1832`). `related()` wraps `joined()` (`:1819-1821`). Through relations also run the first relation's filter (`:1859`, `:2232`).

| Path | Entry point | Reaches `condition()` via | When |
|---|---|---|---|
| Lazy query `post.comments()` | `AnyRelation::query` (`dbc/model/relation.rs:2072-2095`) | `joined()` at `:2073`, and again in `attributes(self.condition())` at `:2083`, which fills creates | build |
| Eager `with(Rel)` | `Eager` stores only `&'static dyn AnyRelation` plus the related builder (`:381-384`). `Loader::load` (`:586-589`) → `load_into` (`:2007-2016`) | `joined()` at `:2014` | run (`load_all`, `:887-900`) |
| `models.load(Rel)` / `load_missing` | `__load` → `load_all` (`:905-909`); `load_missing` (`:2135-2158`) | `load_into` → `joined()` | run |
| `with_count` and other aggregates | `Aggregated::load` (`:623-629`) → `aggregate_into` (`:2022-2032`) | `joined()` at `:2030-2031` | run |
| `has`, `has_where`, `doesnt_have`, `doesnt_have_where` | `Builder::has` and siblings (`:829-883`) → `IntoHas::__exists` → `__RelationMethod::__exists` (`:253-255`) | `exists()` (`:2161-2168`) → `related()` | build |
| `Rel.exists()`, `Rel.exists_where(..)` | `Relation::exists` / `exists_where` (`:164-180`) | `exists()` → `related()` | build |
| `Rel.count()`, `count_where` | `:191-206` | `count()` (`:2124-2132`) → `related()` | build |
| `latest_of_many` and `of_many` picks | `picked()` → `candidates()` (`:1935-1938`) | `joined()` | follows the calling path |
| `#[belongs_to_many]` and morph-to-many handles | `ManyToMany::__new` (`dbc/model/many_to_many.rs:82-99`) | `relation.condition()` at `:87`, plus `relation.query(parent)` at `:95` | build; held as a snapshot (§4) |
| Nested route bindings | `__scope_through` → `relation.query(&parent)` (`lr/model/route.rs:167-180`); `__scope_owned` checks `relation.condition().is_some()` per request (`:188-208`) | as for the lazy query | build, on each request |

### 4. `ManyToMany` keeps a snapshot

- `ManyToMany` stores `filter: Option<Condition>` and `join_values: Values`, both computed once in `__new` (`dbc/model/many_to_many.rs:55-64, 82-99`). The `Definition` above it isn't cached; each `post.tags()` call makes a new value.
- `detach` filters its keys through `in_relation()` (`:249-262`, `:387-398`). `sync` and `toggle` read the linked keys through `linked()`, which uses the stored `query` whenever `self.filter` is `Some` (`:370-383`). `update_join_row` also writes only to rows that pass `in_relation()` (`:349-366`).
- `attach` copies only the top-level `eq` equalities of the stored filter into the join row (`join_values`, `:596-604`). A create through the relation uses `attributes()` in the same way (`dbc/model/write.rs:724-735`).
- If a typed `#[join_row]` column is required and neither the filter nor the caller gives it a value, `attach` fails (`many_to_many.rs:212-233`).

### 5. What the docs say

- **Guide:** `docs/model-relationships.md:360-449` lists the paths a filtered relationship restricts: `user.published_posts()`, `with`, `with_count`, `has`, `has_where`, `doesnt_have_where`, creates, belongs-to-many writes, through relations and nested route bindings. It allows a scope call such as `filter = Post::published()` (`:391`). It says nothing about when the expression is evaluated.
- **Rustdoc / docs.rs:** the doc comment on the re-exported `#[model]` attribute (`lr/model/mod.rs:345-355`, on `pub use laravel_rust_model_macros::model` at `:446`) appears as `laravel::model::model` on docs.rs (<https://docs.rs/laravel-rust/0.2.0/laravel/model/attr.model.html>, fetched 2026-12-08). It describes the same paths and also has no timing statement.
- **Hidden items:** `Definition`, `AnyRelation` and the `Filter` alias are hidden or private (`lr/model/mod.rs:40-53` re-exports `Definition` and `AnyRelation` under `#[doc(hidden)]`; `Filter` isn't `pub`). The "builds its condition each time a query needs it" comment appears in neither the guide nor docs.rs.
- **Related documented behaviour:** the date helpers "evaluate against Laravel's application clock in UTC when the condition is built" (`docs/queries.md:461`). A relationship filter such as `Post::published_at.is_past()` is correct only because the filter is rebuilt for each query. No doc page combines the two.

### 6. History and upstream

- I downloaded the 0.1.0 and 0.1.6 crates from crates.io:
  - **0.1.0** has the same `type Filter = fn() -> Option<Condition>` with the same comment (`laravel-rust-database-0.1.0/src/model/relation.rs:1556-1558`) and the same `|| into_condition(..)` expansion (`laravel-rust-model-macros-0.1.0/src/relation.rs:751`).
  - **0.1.6:** `model/relation.rs` and `model/many_to_many.rs` in `laravel-rust-database`, and `relation.rs` in `laravel-rust-model-macros`, are byte-identical to 0.2.0.
- **Upstream `laravel/rust-framework` branch `0.x` at `eb0a7ab`** (2026-12-08) is 34 commits ahead of `v0.2.0`. Those commits do change `crates/database/src/model/relation.rs` and `many_to_many.rs`. The filter design is unchanged:
  - `type Filter = fn() -> Option<Condition>` with the same comment is now at `relation.rs:1616-1618`, and `condition()` at `:2409-2410`;
  - `ManyToMany::__new` still calls `relation.condition()` (`many_to_many.rs:88`);
  - the macro expansion is still at `macros/model/src/relation.rs:751`;
  - the `filter` section of `docs/model-relationships.md` is unchanged.
- **Upstream tests:** `lr-tests/model_filters.rs:16-84` uses only constant filters. No upstream test would fail if conditions were cached.
- **Release cadence:** crates.io lists 8 releases between 2026-11-29 and 2026-12-04 (0.1.0 to 0.2.0). In 0.x, a minor version may break anything, and hidden items may change in any release.

### 7. Experiment

I built a throwaway crate against the registry copy of laravel-rust 0.2.0, outside the repo at `/Users/kfriars/.claude-personal/jobs/6dbf2890/tmp/research-filter/probe/tests/filter_timing.rs`. It used `database-sqlite` and `sqlite::memory:`, and ran with `--test-threads=1`.

Setup:
- **Models:** `Post` with `#[has_many(filter = visible_comments())] comments` and `#[belongs_to_many(filter = visible_tags())] tags: BelongsToMany<Tag, Pivot>`.
- **Filter functions:**
  - `visible_comments` returns `None` while a global `AtomicBool` is set, and `Comment::approved.eq(true)` otherwise. It counts its calls.
  - `visible_tags` does the same with `Pivot::state.eq("published")`.
  - A third relation reads `laravel::context::get_hidden::<bool>("draft")`.
- **Data:**
  - post 1 has comments `c1` (approved) and `c2` (not approved);
  - post 2 has `c3` (not approved);
  - post 1's join rows are `t1:published` and `t2:draft`.

All observed on SQLite:

| Path | Flag off | Flag on | Flag off again | Calls per query |
|---|---|---|---|---|
| `post.comments().get()` | `[c1]` | `[c1, c2]` | `[c1]` | 2 |
| `with(Post::comments)` | `[[c1], []]` | `[[c1, c2], [c3]]` | `[[c1], []]` | 1 |
| `posts.load(Post::comments)` | `[[c1], []]` | `[[c1, c2], [c3]]` | `[[c1], []]` | 1 |
| `has(Post::comments)` | `[1]` | `[1, 2]` | `[1]` | 1 |
| `has_where(.., approved = false)` | `[]` | `[1, 2]` | `[]` | 1 |
| `Post::comments.exists_where(body = c2)` | `[]` | `[1]` | `[]` | 1 |
| `with_count(Post::comments)` | `[1, 0]` | `[2, 1]` | `[1, 0]` | 1 |
| `post.tags().query().get()` | `[t1]` | `[t1, t2]` | `[t1]` | 3 |
| `with(Post::tags)` | `[t1:published]` | `[t1:published, t2:draft]` | `[t1:published]` | 1 |

- **No caching:** three identical lazy queries in a row made 6 filter calls.
- **Built before the flag flips, run after:**
  - `post.comments()` built with the flag off and run with it on returned `[c1]` (the condition from build time);
  - `has(..)` returned `[1]` (build time);
  - `with(..)` returned `[[c1, c2], [c3]]` (run time);
  - a `post.tags()` handle made with the flag off and queried with it on returned `[t1]` (snapshot).
- **Writes:**
  - `attach(&t3)` with the flag off filled `state = "published"` from the filter.
  - With the flag on (filter `None`), `attach(&t4)` without values failed: "can't insert a `post_tag` row without `state`; pass it with `joined!`". Passing `joined!(Pivot { state: "draft" })` worked.
  - `detach(&t2)` through a handle made with the flag off, run with it on, removed 0 rows, because the snapshot filter excludes `t2:draft`.
- **Context:** the filter that reads `get_hidden` returned `[c1]` with no value, `[c1, c2]` after `context::add_hidden("draft", true)`, and `[c1]` after `forget_hidden`. Two separate `app.scope` runs, one with the hidden value and one without, returned `[c1, c2]` and `[c1]`.

**Not verified:**
- MySQL and PostgreSQL. The filter is called in driver-independent code, so I don't expect a difference.
- Two scopes running concurrently with interleaved awaits. The scopes ran one after the other.
- Through relations, `of_many`, morph-to-many and nested route bindings. I read these in the source but didn't run them.

---

## Implications for publisher

- **The dynamic filter route is viable on the public API.** A relationship can say `filter = publisher::visible::<Post>()`, where the function returns `Option<Condition>` chosen by draft mode. That gives relationship reads the default visibility of unpublished rows that [issue #3](https://github.com/plank/publisher-rs/issues/3) needs, and gives F21 its pivot row visibility. It covers relationship paths only. `Post::query()`, `find` and the root model's route binding never touch a relationship `filter` (capabilities §4).
- **Read draft mode synchronously, and default safely when there is no context.**
  - Draft mode can live in the context as a hidden value. Context is a tokio task-local (`core/context/mod.rs:33-35`), so a synchronous `fn()` can read it.
  - `get_hidden` panics outside the application (`core/context/values.rs:83-94`). A task started with `tokio::spawn` has no context (`core/context/mod.rs:439-450`; `lr/context.rs:16-18`).
  - The filter should check `Context::current()` first and fall back to the published-only condition. Unpublished rows then never leak from a context-less task.
  - Hidden values also travel into queued jobs (capabilities §15).
- **Turning draft mode on and off must wrap both building and running a query.** Lazy relation queries and `has`/`exists` conditions capture the mode when they are built, and `with`/`load` capture it when they run. Publisher's `without_draft_content` (F27) and any temporary draft-mode helper must take a closure that both builds and awaits the query. A builder created outside such a scope won't follow it.
- **Treat `ManyToMany` values as short-lived.** `post.tags()` keeps its filter and the values it fills in from the moment it was made. Publisher's pivot API should call `post.tags()` (or `db::table(spec.table)`) after it settles the mode, and never keep a handle across a mode change.
- **Don't rely on `attach` filling in values while the parent is in draft.**
  - Auto-fill copies only the top-level `eq` equalities of the filter, so it depends on the mode.
  - When the filter returns `None`, nothing is filled in, and a typed `#[join_row]` with required columns makes `attach` fail.
  - Publisher's pivot writes should set the publisher columns explicitly, which capabilities §5 already plans through `db::table(spec.table)`.
  - The app's own `detach`, `sync`, `toggle` and `update_join_row` act only on the join rows that the filter of the moment admits. In one mode an app `sync` can leave rows that are hidden in that mode untouched, and in another it can reach rows that publisher expects to manage.
- **Keep the filter cheap, pure and stable within a request.** It runs up to 3 times per query build and once more for each eager or aggregate load. It mustn't do I/O, and it can't, since it's synchronous. A `#[laravel::once]` value would need `now_or_never` (capabilities §15).
- **Route ownership is decided at compile time.** `#[model]` records `filtered: true` for any relation with a `filter` attribute, even if the function returns `None` at run time (`mm/relation.rs:1002-1012`). When a model has both a filtered and an unfiltered relation to the same child, nested route bindings prefer the unfiltered one (`lr/model/route.rs:106-107, 134-142`). An app that adds `filter = publisher::..` to its only relation to a child is unaffected.
- **Pin the behaviour in publisher's own tests.** Upstream has no test for a filter that changes between queries. Publisher should keep a regression test like §7 (flip draft mode between queries for lazy, eager, `has`, `exists_where`, `with_count` and pivot paths) so a framework upgrade that starts caching fails CI. If the maintainer wants it guaranteed, the upstream ask would be one sentence in the `filter` section of `model-relationships.md`. Filing it is outside this ticket.
