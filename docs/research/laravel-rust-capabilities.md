# laravel-rust 0.2.0: capabilities for the publisher port

Gathered 2026-12-07 for the port of plank/publisher (feature ids F1–F34 come from `php-publisher-inventory.md`). For each capability publisher needs, this records what laravel-rust 0.2.0 offers through its **documented public API**, what is missing, the smallest public-only workaround, and whether a small override would save a lot. Possible overrides are a `#[doc(hidden)]` or `__` item, a `[patch]` of the framework, or an upstream change.

The project rule: publisher uses only the documented public API. An item counts as public when it's re-exported by the `laravel` crate (the `laravel-rust` package) without `#[doc(hidden)]` and isn't `__`-prefixed. One edge case: `db::values!` is documented throughout the guides (models.md:1391-1406, model-relationships.md:1009-1032), but its re-export sits in a `#[doc(hidden)]` block (`lr/db/mod.rs:42-46`). Everything it does is also available through the public `db::Values::new().set(..)` (`dbc/db/builder/expr.rs:2029-2050`), so this report uses `Values` and treats the macro as optional sugar.

**Path abbreviations.** All paths are under `~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/`.

| Prefix | Location |
|---|---|
| `docs/` | `laravel-rust-0.2.0/docs/` |
| `lr/` | `laravel-rust-0.2.0/src/` |
| `dbc/` | `laravel-rust-database-0.2.0/src/` |
| `ev/` | `laravel-rust-events-0.2.0/src/` |
| `http/` | `laravel-rust-http-0.2.0/src/` |
| `core/` | `laravel-rust-core-0.2.0/src/` |
| `mm/` | `laravel-rust-model-macros-0.2.0/src/` |
| `q/` | `laravel-rust-queue-0.2.0/src/` |

**Already established** (not re-researched here):
- The hooks are `creating(&mut Draft<Self>)`, `updating(&mut self, &Changes<Self>)` and `deleting(&self)`. There is no retrieved or saving hook, and each model has one app-written `impl Hooks`.
- `#[model]` always generates `FromRow`, and a custom field type's `Decode` sees the whole row. That is how drafts load (`Drafted<T>` plus a context flag).
- There are no global scopes, model queries select every column, and `update!` writes only the changed columns.
- `Changes` has no public before-model.

**One lever applies everywhere.** Publisher may ship its own proc macros (a derive or attribute) that expand *in the app crate*. That generates the per-model glue the framework won't let a foreign crate write: the `impl Hooks` body, typed column lists, listener registration and pivot specs. The orphan rule stops publisher from writing `impl Hooks for Post` itself, but a macro the app invokes can. Several workarounds below assume this.

---

## Summary table

| # | Capability (F ids) | Available? | Public API | Gap | Smallest public-only workaround | Override worth considering? |
|---|---|---|---|---|---|---|
| 1 | After-write events and package events (F1, F2) | Partial | `model::{Created, Updated, Deleted}`; `Dispatcher::listen` / `listen_at_dispatch`; `Registrar::events()`; any `Send+Sync+'static` type is an event; `event::dispatch` | No wildcard (all-models) listener. Listeners can't touch the caller's model. Muted by `quietly`/`without_events`. Deferred to commit inside a transaction unless `at_dispatch`. Generic events can't be `#[event(at_dispatch)]`, so "before" events can't veto inside transactions | Provider configured with the model list registers `listen_at_dispatch(handler::<M>)` per model. Typed generic after-events (`Published<M>`). Veto-capable "before" callbacks become `Publishable` trait methods, or non-generic `#[event(at_dispatch)]` events | **Yes**: upstream after-write hooks (`created`/`updated`/`deleted` on `Hooks`). Smaller ask: allow `at_dispatch` on generic events. Override option: hidden `__AtDispatch` |
| 2 | Cancelling or redirecting a write; writes in hooks; transactions (F15, F16, F17) | Partial | `Err` from any hook aborts the write. `db::transaction`, `begin`, `after_commit`, ambient transaction joining. `laravel::Error::is` / `downcast_ref` | `deleting(&self)` can't turn a delete into an update: the only way to skip is `Err`, the caller sees an error, and `destroy` aborts at the first one. Hooks aren't wrapped in a transaction with the write | `deleting` updates a clone (`should_delete = true`), then returns a `Suspended` sentinel error. Publisher offers `delete_or_suspend()`. Publisher's multi-row operations use `db::transaction` | **Yes** (small upstream change): let `deleting` signal "skip, report success" |
| 3 | Suppressing hooks and events (F15, F17 hush) | Partial | `.quietly()`, `delete_quietly()`, `model::without_events(fut)`. Query writes and model `update_values` skip hooks *and* events | No per-write "skip hooks" switch | Publisher-owned task-local flags checked inside publisher's own hook and listener functions. `post.update_values(Values)` for raw saves with no hooks and no events | No |
| 4 | Query builder (F10, F11, F12, F21, F23) | Partial | `db::Builder<M>` with `filter`, `scope`, `when`, `when_some`; `col("t.draft->k")` (runtime strings); `& \| !`, `db::any/all`, `db::raw!`. JSON paths compile per driver. `Values::set("draft->k", v)` for JSON writes. `M::META` | **No hook into every query of a model** (`query()`, `find`, route binding, `with`, `has` all skip publisher). Can't rewrite `.filter(Post::title.eq(..))` (F12). No JSON key removal | Extension trait `PublisherQuery for Builder<M>` (`only_published()` and the rest). Condition helpers (`draft_aware(Post::title).eq(x)`). A `Visible<Post>` route extractor. Dynamic relationship `filter` (see 5) | **Yes, top item**: upstream model-level default scope or query hook (`#[model(scope = ..)]` or `Hooks::query`). A `[patch]` of `__query` would be a one-line change, but fragile |
| 5 | Relationships and pivots (F18–F27) | Partial | `#[belongs_to_many]`, `#[morph_to_many]`; `#[join_row]` typed pivot columns; `attach`, `detach`, `sync`, `toggle`, `update_join_row`; `joined()`; `has`, `has_where`, `exists_where`; constrained eager loads; relationship `filter = fn` re-evaluated on every query | No pivot hooks or events. `ManyToMany` can't be wrapped or overridden, and its join-table metadata (keys, morph column) is hidden. `JoinValues` can't take arbitrary columns or JSON paths. Can't intercept the app's direct `attach`/`detach` | App routes pivot writes through publisher's API. App-supplied `PivotSpec` (table, keys, morph). `db::table(spec.table)` writes with JSON paths. Publisher dispatches its own pivot events. Dynamic relation `filter` for F21 | **Yes** (medium upstream change): public join-table accessors on `ManyToMany`, and pivot write events. Override option: hidden `JoinValues::__with` |
| 6 | Authorization (F9) | Partial | Typed policies (`#[policy]`, `Ability`), `Authorizable::can/authorize`, `Request::can/authorize/user`, `Access`. `Context::current().is_request()` | **No named gates.** **No ambient current user** outside a handler or middleware, so a model hook can't check `publish`/`unpublish` | `view-draft-content`: app-registered check run in middleware. `publish`/`unpublish`: middleware stashes the user id in context and an app check reloads the user, or explicit `authorize_publish(&user, &model)` helpers | **Yes** (small upstream change): `laravel::auth::user::<U>()` reading the existing context-local `AuthCache` |
| 7 | Middleware (F13) | Yes | `Registrar::middleware()` (`append`, `prepend`, `web`, `api`, `replace`, `remove`). Routes take `.middleware(x)`. `Middleware` trait. `Request::resembles("admin*")`. `request.uri().query()` | No string aliases (cosmetic). Typed query extraction needs compile-time keys | Export `publisher::Middleware::<User>::new()`. Parse the raw query string for the configurable preview key | No |
| 8 | URL generation (F14) | No (Rust side); partial (templates) | `url::to/route` are free functions with no extension point. MiniJinja `url`/`route` globals can be replaced by a provider | Can't decorate `to()`/`route()` | `publisher::url::{to, route}` wrappers. Override the template globals. Optionally rewrite `Location` on redirects | Low priority (upstream URL-extender hook) |
| 9 | Console commands, migrations, schema helpers (F29, F30) | Yes (generators partial) | `Registrar::commands()`/`discover`; `#[command]`; prompts. Rust-code migrations; `Registrar::migrations().add(..)` for package migrations; public `Blueprint` (`json`, `jsonb`, `rename_column`, `drop_column`) | No public make or stub framework. A package can't build migrations at runtime from a model list | `publisher:migrations` writes files into `database/migrations/` (base path + `std::fs`). `publisher::schema::publishable_columns(&mut Blueprint)` helper, versioned | No |
| 10 | Schema change events (F28) | No | — (`db::listen` only shows SQL text; `Blueprint` internals are private) | Nothing fires on rename or drop | Opt-in migration helpers `publisher::schema::{rename_column, drop_column}` that also fix draft JSON. Optional prune command | Yes (moderate upstream change): schema-changed event or public `Blueprint` accessors |
| 11 | Model discovery (F32) | No | `Model::META` (table, name, morph, columns) | No model registry | Provider builder: `PublisherServiceProvider::new().model::<Post>()`, or publisher's own inventory via its macro | No |
| 12 | Soft deletes (F3 `deleted_at`) | No | Only schema helpers `soft_deletes()` / `drop_soft_deletes` | No `SoftDeletes` model feature | Treat `deleted_at` like any other excluded column (app lists it) | No |
| 13 | Queues (F28 job) | Yes | `#[derive(Queueable)]` with `#[job]` (inventory-registered, works in packages); `.on_queue()`, `.on_connection()`, `dispatch_sync()` | `sync` is a connection, not a queue name. Hidden context travels into jobs | Map PHP `conflicts.queue = 'sync'` to `dispatch_sync()` or a `connection` setting | No |
| 14 | Driver features and JSON | Yes | Features `database`, `database-sqlite`, `database-mysql`, `database-postgres`. `Driver` enum at runtime. `json`/`jsonb` columns | Per-driver JSON typing quirks | Depend on `features = ["database"]` and branch on `driver()` at runtime. Pass-through features are optional | No |
| 15 | Package conveniences (config, install, services) (C5, C6, F6–F8) | Partial | `#[derive(Section)]` config with `config.discover`; container `singleton`, `bind`, `instance`; `laravel::resolve`; `context::add_hidden/get_hidden`; `#[laravel::once]` | No request-scoped binding. `add_hidden` values **propagate into queued jobs**. No job-start event to reset state | `add_hidden` and accept the propagation, or `#[laravel::once]` state (not propagated) read with `now_or_never()` | **Yes** (small upstream change): public typed `context::local<T>()` (exists internally) or non-propagating hidden values |
| 16 | Testing | Yes | `#[laravel::test(app = ..)]` with a custom test app, `app.get/post`, `.acting_as`, `event::fake()` plus asserts, `.only::<E>()`, `app.listener`, `app.swap`, DB assertions | No test-wide `without_middleware`. Gate checks are off outside requests | Build test routes with or without the middleware. A config toggle to run checks in tests | No |

---

## 1. After-write events and listeners; package-defined events (F1, F2)

**Available: partial.**

### Public API

**The model events.**
- `laravel::model::{Created<M>, Updated<M>, Deleted<M>}` are plain structs. Each has a `model` field, and `Updated` also has `changes` (`dbc/model/lifecycle.rs:375-399`; re-exported inline in `lr/model/mod.rs:54-64`).
- **When `Created` fires:** after the INSERT, with the model *read back from the inserted row* (`dbc/model/create.rs:836-837`), so it passed through `FromRow`/`Drafted<T>`.
- **When `Updated` fires:** after the UPDATE (`dbc/model/update.rs:515-528`). It doesn't fire when nothing changed or when the hook undid every change (`update.rs:479-486`; models.md:1261).
- **When `Deleted` fires:** after the DELETE (`dbc/model/write.rs:514-524`).

**Listeners.**
- `Dispatcher::listen` and `Dispatcher::listen_at_dispatch` (`ev/event/mod.rs:266-297`).
- A package's provider reaches the dispatcher with `Registrar::events()` (`lr/container/registrar.rs:153`).
- An app reaches it with `with_events` (`lr/foundation/mod.rs:539`).
- `#[listener]` discovery: packages opt in with `app.events().discover(env!("CARGO_CRATE_NAME"))` (events.md:76-86, 106).

**Package events.** An event is any `Send + Sync + 'static` type, with no trait required (`ev/event/mod.rs:160-177`). `#[derive(Event)]` only adds `.dispatch()` and `.dispatch_background()` (`:127-158`). `laravel::event::dispatch(e)` (`:445-448`). Apps listen with `#[listener] async fn f(e: Event<publisher::Published<Post>>)`. Generic event types are fine: `Created<M>` is the precedent.

### Answers

**Generic listeners: no.**
- Listeners are keyed by the exact `TypeId` (`ev/event/mod.rs:241-243, 321-324, 386-395`). The docs say: "Dispatching runs every listener registered for this exact event type" (`:409`).
- `#[listener]` rejects generic functions (`:31-35`).
- A monomorphised generic function does work with `events.listen(on_updated::<Post>)`. So listeners can be registered per model, but only by code that knows the model types.

**Mutating or re-saving: no direct mutation.**
- `Event<T>` is a read-only `Arc` handle (`:160-205`), and `event.model` is a clone. The caller's in-memory model can't be reached.
- A listener may clone the model and `update!` it. That runs `updating` again and dispatches another `Updated`, so it needs a recursion guard, and the caller's copy goes stale.

**Sync or queued.**
- Sync by default. Listeners are awaited one after another, in the caller's task and context (`:386-395, 407-414`).
- Queued only with `#[listener(queued)]` (events.md:182-236).
  - Queued `Updated.changes` holds column names only (`lifecycle.rs:166-167`).
  - `Deleted` can't be queued (`ev/event/mod.rs:52-54`).

**Transactions.**
- Inside a transaction, a listener is held until the outermost commit and discarded on rollback, unless it was registered with `listen_at_dispatch` / `#[listener(at_dispatch)]` or the event is `#[event(at_dispatch)]` (events.md:330, 371-398; `ev/event/mod.rs:489-518`).
- A held listener's error surfaces as `AfterCommitError` from `db::transaction` (events.md:371).

**Ordering.**
- Registration order per event type. Providers register first, then the app's discovered `#[listener]`s (sorted by path), then `with_events` closures (`ev/event/mod.rs:235-239, 329-356`).
- The first error stops the remaining listeners, and earlier side effects stay (`:411-413`; events.md:146).
- Inside a transaction, the `at_dispatch` listeners run at dispatch and the rest at commit.

**Muting.**
- `.quietly()`, `delete_quietly()` and `model::without_events` mute *every* model event, publisher's listeners included (`lifecycle.rs:401-440`; models.md:1624-1647).
- `event::fake()` stops all listeners, publisher's included (`ev/event/mod.rs:366-372`). That matches PHP, where `saveQuietly` and `Event::fake` also skip publisher's model-event handlers.
- **Asymmetry:** in Rust, *hooks* still run under `quietly`/`without_events`/`fake`. Publisher's pre-write logic (in the hook) still happens while its after-write listeners don't. PHP skips both.

**Package events and cancellation.**
- A listener's `Err` stops the dispatch, and `dispatch` returns that error. Publisher can therefore `?` a `Publishing<M>` dispatch inside its `updating` hook to abort the write.
- That only holds outside a transaction, or when the listeners run at dispatch. Inside a transaction, ordinary listeners are deferred and can't veto.
- `#[event(at_dispatch)]` is rejected for generic types (`ev/event/mod.rs:133-135, 153-157`). The mechanism behind it is the hidden `__AtDispatch` inventory (`:642-659`).
- Publisher's own revert and publish operations will run in transactions (§2), so this matters in practice.

### How publisher would use it

**PHP `saved`-phase handlers.** These are `published`/`unpublished`, `drafted`/`undrafted`, and the pivot flush, publish and publish-attributes on publish (F2's built-in listeners). They become per-model `listen_at_dispatch` listeners on `Created<M>` and `Updated<M>`. The provider registers them from its model list (§11). Using `at_dispatch` makes them run immediately and inside the caller's transaction.

**The 26 PHP events.** After-the-fact notifications become typed generic structs (`Published<M> { model }`, `Reverted<M>`, `PivotDraftAttached<P, N> { .. }`) that publisher dispatches.

**Veto-capable "before" events** (`publishing`, `unpublishing`, `reverting`, `suspending`, `pivotDraftAttaching`, …) have three public options:
- **(a)** Make them methods on publisher's `Publishable` trait (`fn publishing(&mut self) -> impl Future<Output = Result<()>>`, default `Ok`). They're typed, can mutate the model, and are never deferred. *Recommended.*
- **(b)** Non-generic `#[event(at_dispatch)]` structs carrying a type-erased model (`Arc<dyn Any + Send + Sync>` plus `fn model::<M>() -> Option<&M>`).
- **(c)** Document that app listeners must be `#[listener(at_dispatch)]`. That fails silently when forgotten.

### Gap

- No wildcard listener.
- No after-write *hook*. An after-write event is the only extension point, and it is muted, deferred, and blind to the caller's copy of the model.
- Generic events can't be `at_dispatch`.

### Override worth considering

**Yes.**
- **Upstream:** `created(&mut self)`, `updated(&mut self, &Changes)` and `deleted(self)` methods on `Hooks`. They would run inside the write future, after the statement, with no muting or deferral. That one change removes the listener registration, the muting asymmetry and the stale in-memory model problem, and gives a true PHP `saved` phase.
- **Smaller upstream ask:** allow `#[event(at_dispatch)]` on generic types.
- **Override option:** publisher's app-side macro does `inventory::submit!(__AtDispatch { type_id: || TypeId::of::<Publishing<Post>>() })` per model. That uses a hidden item and needs the inventory crate.

---

## 2. Cancelling a write from a hook; DB writes in hooks; transactions (F15, F16, F17)

**Available: partial.**

**Aborting a write.**
- An `Err` from `creating`, `updating` or `deleting` stops the write and returns the error to the caller (`dbc/model/lifecycle.rs:50-53, 67-95`).
- After an `updating` error, the model keeps its pre-update values (`:79-82`).
- `updating` may change `self`, and the update writes those changes. If the hook undoes every change, nothing is written and no event fires (`update.rs:483-486`; models.md:1573).
- The hook's changes also stay in the caller's model (`*model = updated`, `update.rs:254-256`).

**Turning a delete into an update (F17): not directly.**
- `deleting(&self)` is immutable and can only return `Ok` (delete) or `Err` (abort).
- **The workaround:**
  1. `let mut copy = self.clone();`
  2. `copy.update_values(Values::new().set("should_delete", true))`. This skips hooks and events. Alternatively use `update!(copy { should_delete: true })` under a publisher "inside suspension" flag, which re-runs publisher's `updating`.
  3. Dispatch publisher's `Suspending`/`Suspended`.
  4. Return `Err(Suspended.into())`.
- The caller's `post.delete().await` then returns `Err`. Callers must test `err.is::<Suspended>()`, which works through `laravel::Error::is` / `downcast_ref` (`core/error.rs:227-241`).
- `Post::destroy([..])` stops at the first error and keeps the earlier deletes (`dbc/model/write.rs:528-541`; `lifecycle.rs:91-92`). One suspended model aborts the rest of the batch.
- Unhandled in a handler, the sentinel renders as an error response. Give it an explicit status.

**DB writes inside hooks: yes.**
- Hooks are plain async code awaited inside the write future in the caller's task. Their queries join any ambient transaction: "every query on the transaction's connection joins the transaction, even queries that don't go through `tx`" (database.md:769).
- Saving other models from a hook runs *their* hooks and events (and recursion, if they are the same type).

**Are hooks wrapped in a transaction? No.**
- Update and delete open no transaction: the sequence is hook, then statement, then event (`update.rs:224-264, 471-521`; `write.rs:514-524`).
- Create opens one only when it writes related rows (`create.rs:332-338, 467-497`), and then `creating` runs inside it.
- A hook can't wrap the model's own statement in a transaction, because the statement runs after the hook returns.

**Transactions: yes.**
- `db::transaction`, `transaction_with_attempts`, `begin`/`commit`/`rollback`, and savepoints when nested (database.md:723-857).
- `db::after_commit` (database.md:803-830).
- `outside_transaction()` for writes that must survive a rollback (database.md:776).
- Model events wait for the commit (events.md:330).

**How publisher would use it.**
- `revert()` (F15), dependent syncing (F16) and the publish flows run inside `db::transaction`, with publisher's internal listeners on `at_dispatch` (§1).
- The model's `impl Hooks` (written by publisher's macro) calls `publisher::hooks::{creating, updating, deleting}`. Those may query and save dependents.

**Gap.**
- `deleting` has no "skip but succeed" outcome.
- A plain `update!` isn't atomic with the hook's side writes. PHP's `save()` isn't wrapped in a transaction either, so that part is parity.
- `Draft<M>` has no public iteration or untyped get (`lifecycle.rs:103-133`; `values()` is `pub(crate)`). Generic "snapshot every draftable column" at create time needs the typed column list, which publisher's macro can generate. `updating` has the full `self`, so `M::META.columns[i].value(&self)` (`dbc/model/mod.rs:155-198`) works generically there.

**Smallest workaround.** The `Suspended` sentinel, plus a publisher `delete_or_suspend(self) -> Result<DeleteOutcome>` extension method that apps should use. Document the `destroy` caveat.

**Override worth considering: yes, a small upstream change.** Let `deleting` return a skip outcome: a `Result<Proceed>`, or a framework `SkipWrite` error that `delete` maps to `Ok(())` and `destroy` continues past. That removes the sentinel, the error-path handling in every caller, and the `destroy` abort.

---

## 3. Suppressing hooks and events (hush; F15, F17)

**Available: partial.** Events can be suppressed; hooks can't.

**Events.**
- `.quietly()` on create and update builders (`dbc/model/update.rs:192-197`; `create.rs:437-441`).
- `delete_quietly()` (models.md:1627-1633).
- `model::without_events(fut)`, a task-local scope. "Work that `future` spawns with `tokio::spawn` still dispatches events" (`lifecycle.rs:401-427`). Hooks still run (models.md:1635).

**Hooks.** There's no switch to skip them. Hooks are skipped only by writes that bypass model instances (models.md:1649-1660):
- query `update!`, `update()`, `update_values`, `delete`;
- `insert` and `upsert`;
- **model `update_values`**, which "updates the row and reloads it" (models.md:1402-1406; `Builder::update_values` at `update.rs:602`). This is the public save that runs no hooks and no events. It writes raw `Values`, so column names aren't compile-checked. JSON paths work.

**Hushing named handlers (PHP `laravel-hush`).** The app's `impl Hooks` calls into publisher, so publisher already controls whether its own handler does anything. Publisher defines task-local flags (`tokio::task_local!`, or the context, §15) and scoping helpers such as `publisher::without_publishing_handlers(async { .. })`, and checks them inside its hook and listener functions.

**How publisher would use it.** Revert step 4 ("saveQuietly without the publishing handlers") becomes either `post.update_values(..)` (no hooks, no events, reload) or `update!(..).quietly()` inside a publisher hush scope. Sync without events (F19) becomes `without_events` plus publisher flags.

**Gap.** Can't skip the *app's* own hook logic for one write. PHP hush can't either, except by name.

**Override:** no.

---

## 4. Query builder (F10, F11, F12, F21, F23)

**Available: partial.** Building queries is fully supported; intercepting them isn't possible.

### Building

- **Model queries:** `laravel::db::Builder<M>` (inline re-export, `lr/db/mod.rs:47-58`). Key methods:
  - `filter(impl IntoCondition)` (`dbc/db/builder.rs:511`); `Option<C>` is accepted and `None` is skipped (`expr.rs:1435`);
  - `scope(FnOnce(Self) -> Self)` (`:703`);
  - `when` (`:717`) and `when_some` (`:729`);
  - joins, unions and subqueries (queries.md:350-410, 636-693).
- **Conditions:**
  - `col(impl AsRef<str>)` takes runtime strings, including `table.column` and JSON paths `col("posts.draft->title")` (`expr.rs:25-27, 383-401`).
  - Combine with `&`, `|` and `!`. Every `filter` call is parenthesised, so an `|` can't escape (queries.md:270-293).
  - `db::any` / `db::all` (queries.md:295-328) and `db::raw!` (queries.md:696-733).
  - Typed: `Column::{eq, ne, is_in, is_null, ..}`, `Column::name()`, `Column::expr()`, and `Column::path()` on JSON columns (`dbc/model/column.rs:142-523`). `Column::get` / `__get_mut` are hidden (`:147-153`).
- **Generic metadata:** `M::META.{table, name, morph, key, columns[i].name, columns[i].value}` (`dbc/model/mod.rs:109-198`, public).
- **Extension traits:** a local trait on the foreign `Builder<M>` is allowed by the orphan rule, as in `impl<M: Publishable> PublisherQuery for Builder<M> { fn only_published(self) -> Self { .. } }`. Free condition functions are the documented "scope" pattern (models.md:616-673).
- **JSON path conditions per driver** (`dbc/db/builder/compile.rs:176-183, 454-467, 812-839`):

  | Driver | How a path reads | Notes |
  |---|---|---|
  | PostgreSQL | `"draft"->>'title'` as text | Non-text values compare as `::jsonb` |
  | MySQL / MariaDB | `json_unquote(json_extract(draft, '$."title"'))` | Booleans compare as text. `is_null` distinguishes a JSON null from a missing key using `json_type` |
  | SQLite | `json_extract(draft, '$."title"')` | Native types |

  Compare with the type the document holds: "On SQLite, `col("options->size").eq("3")` doesn't match `{"size": 3}`" (queries.md:422). Selected scalars come back as text on PG and MySQL but as numbers on SQLite (queries.md:435). `json_contains`, `json_has_key` and `json_length` are also available (queries.md:424-433).
- **JSON path writes:** `Values::new().set("draft->title", v)` compiles to `jsonb_set` on PG and `json_set` on MySQL and SQLite (`compile.rs:1168-1228`; `expr.rs:2029-2050`), via `Builder::update_values` or the model's `update_values`. The parent key must exist (§10). **There's no key removal or rename.**

### Intercepting: no hook into every query

- `Post::query()` is `__query::<M>()`, a plain `Builder` with nothing injected (`mm/model.rs:652-655`; `dbc/model/query.rs:21-26`). `find`, `all`, `first_where` and route model binding (`lr/model/route.rs:16-20`) all go through it.
- `#[model]` takes only `table`, `connection`, `route_key`, `morph`, `hooks` and `searchable` (`mm/model.rs:45-63`).
- `db::listen` only observes. `DatabaseManager::before_executing` can *reject* a query but can't rewrite it (`dbc/db/diagnostics.rs:224-235`).
- `BuilderInternals` isn't re-exported by `laravel::db`, so there's no inspecting or removing filters. None is needed without global scopes.
- The one place a context-dependent condition is applied automatically is a **relationship `filter`**, which is re-evaluated on every query (§5).

### How publisher would use it

- **F11:** an extension trait providing `only_published()`, `only_draft()`, `without_queued_deletes()`, `only_queued_deletes()`, and `visible()` (the F10 rule for the current context). Each is also a free `Condition` function (`publisher::is_published::<M>()`).
- **F12:** Rust can't rewrite `.filter(Post::title.eq(x))`. Publisher offers `publisher::draft_aware(Post::title).eq(x)`, which builds `(status = published AND title = x) OR (status <> published AND draft->title = x)` from `Column::name()`, the `Publishable` status column, and `col(format!("{}.{}->{}", M::META.table, draft, name))`. Apps opt in per filter.
- **F23:** the same helper over pivot columns: `(draft->c IS NOT NULL AND draft->c op v) OR (draft->c IS NULL AND c op v)`.
- **F10 default visibility:**
  - every model query must call `.visible()`;
  - route binding uses a publisher extractor (`Visible<Post>` / `publisher::ensure_visible(&post)?` returning 404);
  - relations use a dynamic `filter` (§5).
  - Content overlay still happens in `Drafted<T>` decode.

### Gap

F10 has no equivalent. Any query the app forgets to scope shows unpublished rows to the public. In PHP the global scope makes that impossible. This is the single largest behavioural difference.

### Override worth considering

**Yes, and it's the top item.**
- **Upstream:** a model-level default-query hook, `#[model(scope = path::to_fn)]` or `Hooks::query(Builder<Self>) -> Builder<Self>`, applied in `__query`, plus an opt-out such as `query_unscoped()`. That covers `query`, `find`, route binding, `with`, `has` and relation queries at once.
- A `[patch]` of `dbc/model/query.rs:21-26` is a tiny diff but must track every framework release.

---

## 5. Relationships and pivots (F18–F27)

**Available: partial.**

### Public API

- **Declarations:**
  - `#[belongs_to_many]` with `table`, `foreign_join_key` and `related_join_key` (model-relationships.md:165-225).
  - `#[morph_to_many(J::field)]` / `#[morphed_by_many]` through a `#[join_row]` holding a `MorphKey<E>` (model-relationships.md:1667-1772). Every query and write is scoped by type.
- **Pivot columns:**
  - `#[join_row(table = "..")]` with typed fields, `Joined<N, J>` exposing `.join`, and `relation().joined()` queries (model-relationships.md:1037-1143).
  - Typed join-row columns work in `filter`, `has_where`, `doesnt_have_where`, `with_count`, eager constraints, `latest`, `pluck` and `value` (model-relationships.md:1146-1220).
  - Untyped access: `col("post_tag.should_delete")`, `col("post_tag.draft->x")`.
- **Writes:** `attach`, `detach` (a hard DELETE), `sync`, `toggle` (both return `SyncChanges`), `update_join_row`, and `create` / `create_many` through the relation (model-relationships.md:954-1034; `dbc/model/many_to_many.rs:107-366`).
  - With `J = ()`, values are `db::Values`, so arbitrary columns and JSON paths work.
  - With `J: JoinRow`, `J::Values` is `JoinValues<J>`, built only through `joined!` or `J::values()` with typed setters. `JoinValues::__new`, `__with` and `__set` are hidden (`dbc/model/join_row.rs:268-292`).
- **Existence and eager loading:**
  - `has`, `has_where`, `doesnt_have(_where)`, `Rel.exists()`, `exists_where`, `Rel.count().ge(n)` (model-relationships.md:494-596).
  - `with(Rel.query(|q| ..))` with nested constraints, and per-parent `limit` (model-relationships.md:598-676; `Relation::query`, `dbc/model/relation.rs:123-153`).
- **Relationship `filter`:** `filter = expr` becomes `Definition::filter(|| IntoCondition::into_condition(expr))` (`mm/relation.rs:749-751`), stored as a `fn() -> Option<Condition>` (`dbc/model/relation.rs:1569, 1765-1767`) and **called every time the relation query is built** (`:2170-2172, 1831-1832`).
  - It applies to relation queries, eager loads, `has`, `with_count` and scoped route bindings (model-relationships.md:379-391, 449).
  - On `#[belongs_to_many]` it also limits `detach`, `sync`, `toggle` and `update_join_row` to matching rows, and `attach` auto-fills join columns that the filter constrains with `eq` (model-relationships.md:402-433; `many_to_many.rs:370-398`).
  - A publisher function that reads the draft context and returns `Option<Condition>` therefore gives F21's mode-dependent pivot visibility with public API.
  - **Caveat:** the guide presents `filter` as a fixed condition. Evaluation on every query is visible in the source but isn't documented. Prototype and test it, including the `attach` auto-fill and `sync` scoping interplay.

### Answers

- **Do pivot operations fire hooks or events?** No. The `ManyToMany` writes call `Builder::insert/delete/update` directly (`many_to_many.rs:180-366, 405-440`), and builder writes never run hooks or events.
- **Can a package wrap or override them?**
  - `ManyToMany` is a concrete struct with private fields (`many_to_many.rs:55-63`) and a hidden constructor `__new` (`:81-82`).
  - The relation metadata types (`AnyRelation`, `Definition`, `JoinTable`) are hidden (`lr/model/mod.rs:41-53`).
  - A package *can* add methods with an extension trait on `ManyToMany<P, N, J>`, but can't read its join table, its parent and related key columns, or its morph column from it. The only public pivot metadata is `JoinRow::TABLE` (`join_row.rs:82-84`).
  - Apps can always call `post.tags().attach(..)` directly, which bypasses publisher.
- **Pivot models:** `#[join_row]` structs. Whether a custom field type such as `Drafted<T>` works inside a `#[join_row]` (F22, F26) needs a prototype: join-row columns are selected under aliases (`JoinColumn.selected`, `join_row.rs:99-109`), so the field's `Decode` sees aliased names.

### How publisher would use it

- **F18:** apps declare relations normally. Publishable ones add `filter = publisher::pivot_visible::<PostMedia>()` and are registered with publisher through a `PivotSpec { table, parent_column, related_column, morph: Option<(column, name)> }`. The spec comes from publisher's macro or from naming conventions.
- **F19, F20:** publisher's API takes over pivot writes: `publisher::pivot(&post, &POST_MEDIA).attach(..)` / `detach` / `sync` / `update` / `flush` / `publish` / `reattach` / `discard` / `force_detach`.
  - It uses `db::table(spec.table)` with `Values`, which allows JSON-path merges into `draft`.
  - It falls through to the native `ManyToMany` methods when the parent is published.
- **F21:** dynamic relation `filter`.
- **F22, F26:** `Drafted` in the join row if the prototype works; otherwise an explicit `publisher::pivot_attributes(&joined)` overlay.
- **F23:** condition helpers (§4).
- **F24:** framework `has` and `exists` already handle self-relations and aliasing (`update.rs:423-449` notes the derived-table handling). Re-test the PHP cases.
- **F25:** publisher dispatches its own `PivotDraftAttaching<P, N>` and related events. The veto caveat from §1 applies.
- **F27:** wrap the relation load in `publisher::without_draft_content`.

### Gap

- No pivot events.
- No access to join metadata.
- Can't intercept direct pivot writes.
- Custom-pivot `JoinValues` can't take JSON paths.

### Override worth considering

**Yes, a medium upstream change.**
- **(a)** Public read accessors on `ManyToMany`: `table()`, `parent_column()`, `related_column()`, `morph()`, `parent_key()`. These remove the duplicated `PivotSpec`.
- **(b)** Pivot write events or hooks (`Attaching`, `Attached`, `Detaching`, …), which make the app's direct calls interceptable.
- **(c)** A public `JoinValues::set(name, expr)`.
- **Override option:** hidden `JoinValues::__with(column, Expr)` gives (c) today.

---

## 6. Authorization (F9)

**Available: partial.** (Fork research; claims spot-checked.)

**Public API.**
- There are no named gates: no `Gate::define`, `Gate::has` or string registry. Authorization is typed policy functions: `#[policy]` (docs/authorization.md:25-55), and `Ability<U, Args, M>` implemented for any `Copy` fn or non-capturing closure (`http/auth/policy.rs:158-161`).
- Checks:
  - `Authorizable::can/authorize` take an explicit user (`policy.rs:309-340`; docs/authorization.md:394-426).
  - `Request::can/authorize/user::<U>()/authenticated()` need a `&Request` (`http/auth/request.rs:27-84`).
  - `Access::allowed()/authorize()` return 403 with a message (`policy.rs:66-84`).

**From library code with no request (for example a model hook): no.**
- There's no public way to get the current user.
- The per-request `AuthCache` lives in context internals: `Auth::of` is hidden (`guard.rs:305-312`), `Internals` isn't exported (`core/context/mod.rs:521-525`), and `AuthCache` is hidden (`http/auth/mod.rs:23-24`).
- container.md:377: "Pass the current user and other per-request values to its methods instead".

**Console and queue.**
- There's no user. `Context::current()` plus `is_request()` (`core/context/mod.rs:441, 500`; `lr/context.rs:23-26`) replaces `runningInConsole()`.
- Tests that don't send a request also report `is_request() == false`. PHP still checks gates under `runningUnitTests()`, so publisher needs a test toggle.

**How publisher would use it.**
- `view-draft-content`: the app registers an optional check, for example `Arc<dyn Fn(&Request) -> BoxFuture<Result<bool>>>` via `Registrar::instance`. Publisher's middleware runs it. "Gate undefined" becomes "no check registered".
- `publish` / `unpublish` happen inside hooks:
  - **(a)** publisher's middleware stashes `U::Id` in hidden context and an app-registered check reloads the user. This only works on routes carrying the middleware, whereas PHP checks on every HTTP request.
  - **(b)** explicit `publisher::authorize_publish(&user, &model)` helpers that apps call.

**Gap:** no named gates (cosmetic) and no ambient user (substantive).

**Override worth considering: yes, a small upstream change.** `laravel::auth::user::<U>()` / `Auth::<U>::current()` reading the existing context-local cache would restore PHP semantics. Reaching into `Internals` and `AuthCache` would also work, but breaks the project rule and is fragile.

---

## 7. Middleware (F13)

**Available: yes.** (Fork research; claims spot-checked.)

**Package registration.**
- `ServiceProvider::register` gets `app.middleware()` (`lr/container/registrar.rs:333-336`), which returns a `MiddlewareConfig` with `append`, `prepend`, `web(|g| ..)`, `api(|g| ..)`, `replace` and `remove::<M>()` (`http/http/middleware/pipeline.rs:1012-1121`; packages.md:286-306; middleware.md:104-183).
- The app's `with_middleware` runs afterwards and can remove or replace it (middleware.md:297).

**Apps applying it.** There's no string alias and no named-group registry. Apps use `route.get(..).middleware(X)` or `route.middleware(X).group(..)`, and `without_middleware::<X>()` to exclude (middleware.md:128-209).

**Writing it.**
- The public `Middleware` trait (`pipeline.rs:53-61, 822`) allows a generic `struct PublisherMiddleware<U>` that calls `request.user::<U>()`.
- Global middleware runs before the `web` group's session, "so they can't see the session or the logged-in user" (middleware.md:211-223). Publisher's middleware belongs in `web` or on routes.
- On a route with no guard, `request.user` errors. Treat that as a guest.

**Path matching.** `Request::resembles(pattern)` uses `*` wildcards, trims slashes and is case-sensitive (`http/routing/request.rs:70-74`; requests.md:79-85). It matches PHP `Str::is`, one pattern at a time, so loop over `draft_paths`.

**Query parameters.** Typed `Query<T>` needs compile-time keys, which doesn't suit the configurable `previewKey`. Use the raw `request.uri().query()` (`http/http/request.rs:455`), parse it with `form_urlencoded`, and apply PHP truthiness.

**Timing.**
- `context::add_hidden` before `next.run` is visible to the handler (context.md:34-57).
- Route-model binding happens when the handler's arguments are extracted, *after* route middleware (routing.md:284-298). Bound models therefore decode with the flag already set.

**How publisher would use it.** `publisher::Middleware::<User>::new()` applies, in order:
1. the gate veto (§6);
2. a `resembles` match against `draft_paths`;
3. a truthy preview parameter.

It then sets the draft-content flag.

**Gap:** no aliases (cosmetic). **Override:** no.

---

## 8. URL generation (F14)

**Available: no on the Rust side; partial for templates.** (Fork research; claims spot-checked.)

**Rust side.**
- `laravel::url::{to, route, signed_route, temporary_signed_route, vendor_asset}` are plain free functions (`lr/url.rs:25-30`). `to` joins the origin and path, and `route` reads the internal route table (`http/routing/url.rs:50-85`).
- `route!` and `redirect!` expand to them (`http/url.rs:34-98`).
- There's no generator trait in the container, no replacement hook and no default-query setting. The only hidden item, `url::__private`, is macro plumbing that doesn't help.

**Templates.**
- The MiniJinja `url` and `route` globals are registered first (`http/view/jinja.rs:164-165`), and custom `minijinja(..)` closures run afterwards (`:196`). A provider can register one through `app.views().minijinja(..)` (templates.md:725-747).
- That lets publisher replace `url` and wrap `route` (reading the original from `environment.globals()`) to append `preview=true` when drafts are allowed.

**Redirects.** `Response` derefs mutably to `http::Response` (`http/http/response.rs:85-96`), so publisher's middleware *could* rewrite the `Location` header of 3xx responses. PHP doesn't do this.

**Workaround.** `publisher::url::{to, route}` wrappers that apps call explicitly. PHP only rewrote `to()` anyway (inventory §10 item 4). Add the template overrides.

**Override:** low priority. An upstream URL-extender hook would be nice, but this covers 2 PHP tests.

---

## 9. Console commands, migrations, schema helpers (F29, F30)

**Available: yes; generators partial.** (Fork research.)

**Commands.**
- Registered with `Registrar::commands()` (`lr/container/registrar.rs:386`) and `Registrar::discover(env!("CARGO_CRATE_NAME"))` (`:679`).
- `#[command("publisher:..")]` functions can take `&mut Console`, `Inject<T>` and `Section<T>`; command structs use `commands().add::<T>()` (`laravel-rust-console-0.2.0/src/console/mod.rs:344`).
- "If a consuming application defines a command with the same name, the application's command overrides the package's" (packages.md#commands).
- Prompts: `ask`, `confirm`, `choice`, `multiselect`, `--no-interaction`. Tests script them with `expects_question` (console.md).

**Generators.** There's no public make or stub framework. `make:migration` is private (`lr/db/commands.rs:31-140`). Publisher can copy it with public pieces:
- `laravel::config().app.base_path` (`core/config/app.rs:52`);
- `laravel::now().strftime(..)`;
- `std::fs`, writing to `database/migrations/{ts}_{name}.rs`. The app's `build.rs` already watches that directory.

**Migrations.**
- A migration is a Rust file with `pub async fn migrate(tx: &mut AnyTransaction<'_>)`.
- `db::migrations!(fn migrations = "database/migrations")` reads the directory at compile time, with no inventory involved (migrations.md#registering-migrations).
- Packages ship their own with `app.migrations().add(migrations())` (`registrar.rs:441`; migrations.md#package-migrations; packages.md#migrations). Those can't target the app's tables, though.
- Runtime-built migrations aren't possible: `Migrations::__new` and `Migration::__new` are hidden (`dbc/db/migrations.rs:92-145`).

**Schema helper.**
- `laravel::db::schema::Blueprint` is public, with `json`, `jsonb`, `string`, `boolean`, `default`, `nullable`, `rename_column` and `drop_column` (`dbc/db/schema/blueprint.rs:238, 244, 555, 568`).
- So `pub fn publishable_columns(table: &mut Blueprint)` works: `tx.schema().alter("posts", publisher::schema::publishable_columns)`.
- Version the helper (`schema::v1`), or have `publisher:migrations` write the column calls out in full, so fresh databases don't drift when the helper changes.

**Install command (F30).** It only exists after `cargo add` and `providers.add(..)`, so it can't wire up the provider itself. Its job shrinks to generating migrations and checking config.

**Override:** no.

---

## 10. Schema change events (F28)

**Available: no.** (Fork research.)

**What exists.**
- No event fires on migrations or on column renames and drops (searched every `laravel-rust*-0.2.0` crate). `Change::into_future` (`dbc/db/schema.rs:373-399`) just runs the SQL steps.
- `Blueprint`'s command list is `pub(crate)` (`blueprint.rs:33-60`).
- `db::listen` sees the DDL text, but SQLite rebuilds the table for these changes (`schema.rs:146-160`), so the rename never appears as a plain statement. Don't parse it.

**JSON editing for the fix.**
- The builder can set a JSON path but **can't remove or rename a key** (§4).
- The fix job must either load each `serde_json::Value`, edit it in Rust and write it back, or branch on `driver()` for raw SQL: `json_remove` on SQLite and MySQL, `jsonb - 'key'` on PostgreSQL.

**Workaround.**
- Opt-in migration helpers, `publisher::schema::rename_column(tx, "posts", "bio", "about")` and `drop_column(..)`, that alter the table and then fix the draft keys, either inline in the same transaction or by dispatching the conflict job (which waits for the commit).
- Optionally a `publisher:prune-drafts` command that compares draft keys with `tx.schema().columns(table)`. It catches dropped columns but can't infer renames.

**Gap.** A plain `table.rename_column` goes unnoticed; PHP catches every rename.

**Override: yes, a moderate upstream change.** A schema-changed event, or public read accessors on `Blueprint`. Don't `[patch]`.

---

## 11. Model discovery and registry (F32)

**Available: no.** (Fork research.)

**What exists.**
- There's no model list. The model macros only submit relation route scopes to inventory (`mm/relation.rs:1004`).
- inventory is re-exported only as the hidden `laravel::__inventory`.
- `Registrar::discover` covers services, listeners, commands and the schedule.
- `Model::META` (table, name, morph, columns) is public in rustdoc.

**Workarounds.**
- **(a)** A provider builder, `PublisherServiceProvider::new().model::<Post>().model::<Section>()`. In `register` the provider stores a `PublishableModels` instance (table, type name, monomorphised fn pointers) and registers each model's listeners (§1).
- **(b)** Publisher's own attribute macro submits entries to publisher's *own* `inventory` dependency.

Option (a) is simplest, and it doubles as the per-model listener registration that §1 needs.

**Override:** no.

---

## 12. Soft deletes (F3 `deleted_at`)

**Available: no.** There's no `SoftDeletes` model feature: no `with_trashed`, no restore, and no automatic scope. The schema only has `soft_deletes()` / `drop_soft_deletes` column helpers (schema.md:150, 306). Searching the source finds `deleted_at` only in those helpers and in one doc example.

**Publisher.** The F3 rule "exclude `deleted_at` when the model uses SoftDeletes" becomes "exclude whatever the app lists" (or a default exclusion of `deleted_at` if present in `META.columns`). Nothing to override.

---

## 13. Queues (F28 job)

**Available: yes.** (Fork research.)

**Jobs in a package.**
- `#[derive(Queueable)]` with `#[job] impl` work in a package. Jobs are registered process-wide through inventory and looked up by name (`q/queue/job.rs:372, 413-422`).
- Use a fixed name: `#[job(name = "publisher.resolve_schema_conflicts")]` (queues.md#job-names).

**Choosing the queue.**
- Per dispatch: `.dispatch().on_queue(cfg.queue.clone())`, `.on_connection(..)` or `dispatch_sync()` (`q/queue/dispatch.rs:78, 84`).
- Default on the job: `#[job(queue = "..")]`.
- PHP's `conflicts.queue = 'sync'` is a queue name there. Here `sync` is a *connection*, so map it to `dispatch_sync()` or a separate `connection` setting.

**Context propagation.** Jobs restore the dispatcher's logged *and hidden* context values (`q/queue/payload.rs:90-97, 332-342`; context.md:61: "A queued job starts with the values of the code that dispatched it"). This matters for §15.

**Override:** no.

---

## 14. Driver features and JSON support

**Available: yes.**

**Feature names.**
- `database`, `database-sqlite`, `database-mysql` (which also covers MariaDB) and `database-postgres` (`laravel-rust-0.2.0/Cargo.toml` `[features]`; database.md:55-68).
- The defaults are `inertia` and `minijinja`. Queues need no feature.

**Publisher's dependency.**
- `laravel-rust = { version = "0.2", default-features = false, features = ["database"] }`, as in packages.md#creating-a-package. Its example still says 0.1.
- Cargo merges in the drivers the app enables. `Driver::{Postgres, MySql, MariaDb, Sqlite}` is never feature-gated (`dbc/db/neutral.rs:78-87`), so publisher can branch on `driver()` at runtime. Add pass-through features (`sqlite = ["laravel-rust/database-sqlite"]`, …) only for convenience, or if publisher needs `#[cfg]` code.
- Enable `database-sqlite` in `[dev-dependencies]`, with a CI matrix for the other drivers.

**JSON per driver.**
- `json` is `json` on PostgreSQL, MySQL and MariaDB, and `text` on SQLite. `jsonb` is `jsonb` on PostgreSQL and the same as `json` elsewhere (`blueprint.rs:237-246`).
- Path reads, comparisons and writes are covered in §4.
- Prefer `jsonb` on PostgreSQL: path writes compile to `jsonb_set("draft"::jsonb, ..)` (`compile.rs:1170-1173`).

**Override:** no.

---

## 15. Package conveniences: config, install, services (C5, C6, F6–F8)

**Available: partial.** (Fork research; propagation verified in source.)

**Config.**
- There's no `vendor:publish`. Config is a `#[derive(Section)]` struct discovered in the provider with `config.discover(env!("CARGO_CRATE_NAME"), env)`.
- Defaults come from `#[env(.., default = ..)]` / `#[section(default = ..)]` (`core/config/mod.rs:128-130`). Apps override with `with_config(|c, _| c.section_mut::<PublisherConfig>()..)` (packages.md#configuration).
- The workflow enum and column names belong in types and traits, not config.

**Install.** Two manual steps: `cargo add` and `providers.add(..)`. Providers aren't auto-discovered.

**Container.**
- `singleton`, `bind` (a fresh value on each resolve) and `instance`, plus their `_as` forms (`lr/container/registrar.rs:456-640`).
- `laravel::resolve::<T>()` works from library code anywhere inside the app context (container.md).
- **There's no request-scoped (`scoped`) binding**, so mutable per-request state can't live in the container.

**Per-request state for F6–F8** has two public homes:
- **(a) `context::add_hidden` / `get_hidden`** (`lr/context.rs:24-26`): synchronous, string-keyed and serde-encoded; cleared when the request ends.
  - It is **copied into queued jobs and queued listeners** (`q/queue/payload.rs:96-97, 336-340`). A job dispatched from an admin request would run with draft content allowed. PHP's scoped service resets per job.
  - Tasks spawned with `task::spawn` share it, so nested `with_draft_content` restore guards in concurrent tasks can clobber each other.
- **(b) `#[laravel::once]`** returning `Arc<Mutex<PublisherState>>` (context.md#memoizing-with-once): typed, lasts one context, and isn't propagated, because every job gets a fresh context (`core/context/mod.rs:656-661`).
  - Reading it from synchronous code (`Decode`) requires `.now_or_never()` on the `once` future. That works because its body is ready on first poll, but it is not a documented use.

**Exact fit, not public.** Typed per-context storage exists as `Internals::local<T>` (`core/context/mod.rs:625-627, 775`), and "The `laravel` crate doesn't export this trait" (`:521-523`).

**No job-start hook.** There's no `JobProcessing` event, only `JobProcessed` and `JobFailed` (`q/queue/events.rs`). Publisher can't reset state at the start of the app's own jobs.

**Override worth considering: yes, a small upstream change.** A public `context::local<T>()`, or a hidden-value variant that isn't copied into jobs.

---

## 16. Testing

**Available: yes.** (Fork research.)

**Test application.** `#[laravel::test(app = create)]` with `Application::configure().for_testing(env!("CARGO_MANIFEST_DIR")).with_providers(..).with_routing(..).with_middleware(..).with_auth(..).refresh_database()` (packages.md:600-699; testing.md:111-160). This mirrors PHP's `TestCase` with publisher-middleware routes. Only the test app can register a guard.

**HTTP tests.**
- `app.get/post/..` runs the full middleware stack, with `assert_ok`, `assert_forbidden`, `assert_see`, `assert_json_path`, `assert_redirect_to` and more (testing.md:39-55, 171-186).
- `.acting_as(&user)` (`lr/testing/request.rs:384`).
- There's no test-wide `without_middleware`. Use per-route exclusion, or build the test routes without the middleware.

**Events.**
- `event::fake()` provides `assert_dispatched`, `assert_dispatched_where`, `assert_dispatched_times`, `assert_not_dispatched(_where)`, `assert_nothing_dispatched` and `dispatched::<E>()`.
- `.only::<E>()` and `.except::<E>()` fake selectively, and `app.listener(l, e)` runs one listener (events.md:400-500; `ev/event/fake.rs`).
- Inside a transaction the fake records at commit.
- **Publisher note:** a plain `event::fake()` also stops publisher's own after-write listeners (§1). Pivot-event tests should use `.only::<PivotDraftAttached<..>>()`.

**Other tools.**
- `Application::scope` for non-request code (`lr/foundation/mod.rs:174`).
- `app.swap` / `swap_as` to replace the registered check services per test (testing.md:899-1010).
- DB assertions: `assert_database_has`, `assert_database_missing`, `assert_database_count`, `assert_model_exists` (testing.md:841-878). Each test runs in its own rolled-back transaction.

**Gates.** Gate checks are off outside requests (§6). Publisher needs a config toggle to run them in non-HTTP tests, matching PHP's `runningUnitTests()`.

**Override:** no.

---

## Decisions the maintainer must make

These are the cases where public-only is disproportionately expensive, in rough order of impact. For each, the public-only route is listed first.

1. **Default visibility without global scopes (F10, and through it F11, F21 and route binding).**
   - Public-only: an extension trait (`.visible()`, `only_published()`, …), a `Visible<T>` route extractor or check, and a dynamic relationship `filter` (which relies on its undocumented per-query evaluation). Any query an app forgets to scope leaks unpublished rows.
   - Alternative: ask upstream for a model-level default-query hook (`#[model(scope = ..)]` / `Hooks::query`) with an unscoped escape hatch.
   - A `[patch]` of `dbc/model/query.rs:21-26` is tiny but must track every release.
2. **The after-write phase (F1, F2 `saved` handlers).**
   - Public-only: per-model `listen_at_dispatch` listeners registered by a provider that knows the model list. These are muted by `quietly()` / `without_events` / `event::fake()` while hooks are not, and they can't update the caller's in-memory model.
   - Alternative: ask upstream for `created`, `updated` and `deleted` methods on `Hooks`.
3. **Veto-capable "before" events (`publishing`, `reverting`, `suspending`, `pivotDraft*ing`) inside transactions.** Generic events can't be `#[event(at_dispatch)]`, so ordinary app listeners are deferred to commit and can't veto. Choose one:
   - **(a)** make them `Publishable` trait methods (public; recommended);
   - **(b)** non-generic `#[event(at_dispatch)]` events with a type-erased model;
   - **(c)** require `#[listener(at_dispatch)]` from apps;
   - **(d)** use the hidden `__AtDispatch` inventory from publisher's app-side macro (override);
   - **(e)** ask upstream for generic `at_dispatch`.
4. **Delete suspension (F17).**
   - Public-only: `deleting` updates a clone and returns a `Suspended` sentinel error. Every caller must special-case it, and `destroy` aborts at the first suspended model.
   - Alternative: ask upstream for a "skip but succeed" outcome from `deleting`.
5. **Pivots (F18–F25).**
   - Public-only: apps must route every pivot write through publisher's API, and must declare each pivot's table, keys and morph column again in a `PivotSpec`, because `ManyToMany` hides them. There are no pivot events to catch direct `attach`/`detach`. Custom-pivot (`#[join_row]`) JSON-path writes need `db::table` because `JoinValues` is typed-only.
   - Options: ask upstream for public `ManyToMany` accessors and pivot events, and/or use the hidden `JoinValues::__with` (override).
6. **Per-request state (F6–F8).**
   - `context::add_hidden`: public, but it **propagates into queued jobs** (unlike PHP's scoped service) and is string- and serde-based.
   - `#[laravel::once]` with `now_or_never()`: public, typed, not propagated, but relies on undocumented readiness on first poll.
   - Ask upstream for a public `context::local<T>()` (it already exists internally) or non-propagating hidden values.
   - Whatever is chosen, decide whether jobs should inherit draft mode.
7. **Gates inside model hooks (F9 `publish` / `unpublish`).** There's no ambient current user. Choose one:
   - **(a)** a middleware stashes the user id and an app-registered check reloads the user (routes with the middleware only);
   - **(b)** drop the implicit check for explicit `authorize_publish(&user, &model)` helpers;
   - **(c)** ask upstream for `laravel::auth::user::<U>()`.

   Also decide the test toggle, since checks are off outside requests.
8. **Schema conflict resolution (F28).**
   - Public-only: opt-in `publisher::schema::{rename_column, drop_column}` migration helpers plus an optional prune command. Plain `table.rename_column` goes unnoticed.
   - Alternative: ask upstream for a schema-changed event or public `Blueprint` accessors. Don't parse `db::listen` SQL.
9. **URL rewriting (F14), low stakes.** Explicit `publisher::url::{to, route}` wrappers, MiniJinja `url`/`route` overrides, and optionally `Location` rewriting in middleware. An upstream URL-extender hook is a nice-to-have.
10. **Migration generation (F29), a design choice rather than an override.** Generate files with the columns written out in full, or call a versioned `publishable_columns` helper.
