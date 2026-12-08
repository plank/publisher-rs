# plank/publisher feature inventory (PHP, commit a55f8a4c)

Source: a clone of plank/publisher at `a55f8a4c03b92a5783c18b443615aa86d3c2b04f`. Every path is relative to the package root, and line ranges are inclusive. Gathered 2026-12-07 to plan the rest of the publisher-rs port.

## 0. Layout and scope

- **What exists under `src/`:** Builders, Commands, Concerns, Contracts, Enums, Exceptions, Facades, Jobs, Listeners, Middleware, Relations, Routing, Scopes, Services, and `PublisherServiceProvider.php`.
- **What doesn't exist:** `database/` (no migration stubs; a command generates the migration text), `routes/`, Observers, Blueprint macros, `Events/`. There are no event classes: every event is an Eloquent model event.
- **No media-library integration.** "Media" appears only as a test fixture (`tests/Helpers/Models/Media.php`, the `mediables` table) and as a custom MorphPivot example in the docs.
- **Runtime dependencies:** plank/before-and-after-model-events, plank/laravel-hush, plank/laravel-model-resolver, plank/laravel-pivot-events, plank/laravel-schema-events, spatie/laravel-package-tools (`composer.json:18-26`). The Rust side needs an equivalent for each (see F33).
- **Test suite:** 355 Pest cases. CI runs SQLite only (`.github/workflows/run-tests.yml:32`).

## 1. Core (already ported or understood)

**C1. Workflow status**
- **Files:** `src/Enums/Status.php:7-21`, `src/Contracts/PublishingStatus.php:5-10`, config `publisher.workflow`, `IsPublishable.php:151-154` (`workflow()`), `:43-51` (cast).
- **Behaviour:** a string-backed enum, `DRAFT='draft'` and `PUBLISHED='published'`, with static `published()`/`unpublished()`. Any value other than `published()` counts as a draft, so an app's enum can add states like review or scheduled. The column is cast to the enum class named in config.
- **Constraint:** `publisher:migrations` reads `->value`, so a custom enum must be backed.
- **Tests:** no test uses a custom enum.

**C2. Publisher columns, defaults, casts, hidden**
- **Files:** `IsPublishable.php:28-51`, `:128-146`; `config/publisher.php:9-14`.
- **Defaults:** `status=unpublished()`, `has_been_published=false`, `should_delete=false`.
- **Casts:** status to the enum, draft to json, the two flags to boolean.
- **Hidden from array/JSON output:** `draft`, `has_been_published`, `should_delete`. `status` stays visible.
- **Column names are configurable** (`columns.*`), but no test overrides them.

**C3. has_been_published**
- **Files:** `HasPublishableAttributes.php:38-40`, `IsPublishable.php:230-233`.
- **Behaviour:** the `publishing` listener sets it to true, and nothing ever resets it. It drives public visibility (F10), whether revert is allowed (F15), suspension (F17), and pivot semantics.

**C4. Drafting on save: putAttributesInDraft / publishAttributes**
- **Files:** `HasPublishableAttributes.php:42-52`, `:155-176`, `:269-285`.
- **Saving a non-published model:**
  - takes a full snapshot of the draftable attributes into `draft`;
  - resets dirty real columns to their published values (from `$publishedAttributes` or `original`);
  - after saving, the `drafted` event syncs the draft values back into memory.
- **Saving a published model:**
  - forces each draft key dirty with `original[key] = !value`, so the in-memory value is written;
  - sets `draft` to null.
- **Hazard:** publishing writes whatever is in memory. A model loaded while draft content was restricted holds the live values, so publishing it silently discards the draft.
- **Tests:** `DraftAttributesTest` (16, of which 2 are placeholders), `DraftJsonCastingTest` (9), `Regression/NullPublishedAttributesTest` (2).

**C5. Config** (`config/publisher.php:7-32`)

| Key | Default | Notes |
|---|---|---|
| `workflow` | | |
| `columns.*` | | |
| `urls.rewrite` | `true` | |
| `urls.previewKey` | `'preview'` | |
| `draft_paths` | `['admin*', 'nova-api*', 'nova-vendor*']` | |
| `conflicts.queue` | `'sync'` | |
| `conflicts.listener`, `conflicts.job` | | |
| `ignore.counts` | | **Dead: never read** |

**C6. Service provider** (`src/PublisherServiceProvider.php:16-113`)
- Registers the config file, the `publisher:migrations` command and the install command.
- Binds a **scoped** `'publisher'` service.
- Overrides the URL generator (F14).
- Registers the `publisher` middleware alias.
- Listens for schema changes (F28).

## 2. Model lifecycle

**F1. Save lifecycle orchestration and state predicates**
- **Files:** `IsPublishable.php:53-101`, `:156-233`; contract `src/Contracts/Publishable.php:46-103`.
- **Setup:** adds the global `PublisherScope`, and its `afterEvent('creating'|'updating')` handler runs after every other listener.
- **On each save:**
  - moving to published checks `canPublish`, then fires `publishing`;
  - moving to any other status checks `canUnpublish`, then fires `unpublishing`;
  - then it fires `drafting` (should be drafted) or `undrafting`;
  - the `saved` listener fires `published`/`unpublished`, then `drafted`/`undrafted`.
- **Predicates:**

  | Predicate | True when |
  |---|---|
  | `isBeingPublished` | status is dirty and equals published |
  | `isBeingUnpublished` | status is dirty and doesn't equal published |
  | `wasPublished` / `wasUnpublished` | (status changed or the model was just created) and status does / doesn't equal published |
  | `wasDrafted` / `wasUndrafted` | the current status alone, so drafting events fire on every save of a draft |

- **Quirk:** creating a model directly as a draft fires `unpublishing`/`unpublished` and checks the `unpublish` gate.
- **Tests:** indirect only.

**F2. Model publishing events**
- **Files:** `src/Concerns/FiresPublishingEvents.php:14-244`; `src/Contracts/PublishableEvents.php`.
- **26 observable events:**
  - publishing, published, unpublishing, unpublished
  - drafting, drafted, undrafting, undrafted
  - reverting, reverted
  - suspending, suspended, resuming, resumed
  - pivotDraftSyncing/Synced, pivotDraftAttaching/Attached, pivotDraftDetaching/Detached, pivotDraftUpdating/Updated
  - pivotReattaching/Reattached, pivotDiscarding/Discarded
- **Can't cancel:** `fire*()` ignores listeners' return values. The docs say otherwise (`docs/features/events.md:398-412`).
- **Built-in listeners:**

  | Event | Listener |
  |---|---|
  | `publishing` | sets has_been_published |
  | `drafting` | `putAttributesInDraft`, then `syncPublishingToDependents` |
  | `drafted` | `syncAttributesFromDraft` |
  | `undrafting` | `publishAttributes`, then `syncPublishingToDependents` |
  | `published` | pivot flush, publish, publish-attributes |
  | `deleting` | `handleAutomaticSuspension` |

- **Tests:** `RevertTest` (3 event cases), `SyncPublishingTest` (8 suspend/resume event cases). No tests for event order or observers.

**F3. Draft exclusion rules** (`HasPublishableAttributes.php:178-262`, `:291-326`)
- **Never drafted:**
  - the primary key, `created_at`, `updated_at`;
  - status, draft, has_been_published, should_delete;
  - the dependsOn foreign key and its morph type;
  - `deleted_at` when the model uses SoftDeletes;
  - anything listed by `excludedFromDraft()`.
- **Also skipped:** attributes shadowed by a public property declared on a class other than `Model`, `<rel>_count` aliases (unless `$ignoreCounts = false`), and `<rel>_sum_*` aliases (unless `$ignoreSums = false`).
- **Matching:** `isExcludedFromDraft` strips a `<table>.` prefix before comparing.
- **Gaps:** withAvg/withMin/withMax/withExists aliases aren't excluded.
- **Tests:** `PropertyShadowedDraftTest` (3), `Regression/DraftAggregatesTest` (4), `DraftAllowedQueriesTest` (3). The SoftDeletes exclusion is untested.

**F4. Loading drafts on retrieval** (`HasPublishableAttributes.php:26-36`, `:55-70`; `IsPublishable.php:171-184`; `DraftException`)
- **When it applies:** draft content is allowed (F6), the raw `status` and `draft` are non-null, and the model isn't published.
- **What it does:** overlays the draft's values, stashes the raw live values in `$publishedAttributes`, and syncs `original` so the model isn't dirty. Keys missing from the attributes (a partial select) are skipped.
- **DraftException:** effectively reachable only when the database holds the JSON literal `'null'`. It has 0 tests.
- **Tests:** `SyncAttributesFromDraftTest` (7), `DraftAttributesTest` (1), `MiddlewareTest` (3, end to end), `DraftJsonCastingTest` (about 3).

**F5. Published-attribute accessors** (`HasPublishableAttributes.php:22`, `:77-153`)
- **API:** `getPublishedAttributes()` / `getPublishedAttribute($key)` return the live column values on a draft model. `setPublishedAttribute(s)` stages a published value, which a draft save writes only if that key is also dirty.
- **Tests:** `DraftAttributesTest` (7), `DraftJsonCastingTest` (2), `SyncAttributesFromDraftTest` (2).

## 3. Runtime context: the Publisher facade and service

All of these live in `src/Services/PublisherService.php`, behind the `Publisher` facade.

**F6. Draft-content context** (`:16`, `:62-106`)
- **State:** a boolean scoped to the request or job, default false (public).
- **API:** `allowDraftContent`, `restrictDraftContent`, `withDraftContent(fn)`, `withoutDraftContent(fn)` (these two nest and restore the value in `finally`), `draftContentAllowed`, `draftContentRestricted`.
- **Read by:** F4, F10, F12, F14, F21-F23, F26.

**F7. Draft pivot constraints context** (`:18`, `:108-152`)
- **State:** a flag, default true. When restricted, publishable pivot relations skip pivot-row filtering.
- **API:** `allowDraftPivotConstraints`, `restrictDraftPivotConstraints`, `withDraftPivotConstraints(fn)`, `withoutDraftPivotConstraints(fn)`, and the two predicates.
- **Tests:** `PublishablePivotEagerLoadingTest` (1).

**F8. Publisher scope toggle** (`:20`, `:154-198`)
- **State:** a flag, default true. When disabled, `PublisherScope` adds nothing.
- **API:** `enablePublisherScope`, `disablePublisherScope`, `withPublisherScope(fn)`, `withoutPublisherScope(fn)`, and the two predicates.
- **Tests:** `PublisherScopeTest` (7).

**F9. Permission gates** (`:22-60`; `IsPublishable.php:58-70`)
- **Gates:** three optional ones, `publish`, `unpublish` and `view-draft-content`. The package defines none.
- **`canPublish` / `canUnpublish`:** allow when the gate is undefined. When it's defined, `Gate::authorize` throws AuthorizationException.
- **`view-draft-content`:** can only veto, never enable.
- **Console:** gates run only outside the console, or in unit tests. Artisan commands and queue workers bypass them.
- **Docs disagree:** they claim default gates exist and that save returns false.
- **Tests:** `GatesTest` (2), `EnableDraftContentTest` (1), `MiddlewareTest` (1).

**F32. Publishable model discovery** (`:203-206`)
- **API:** `Publisher::publishableModels()` uses laravel-model-resolver.
- **Tests:** `PublisherTest` (1).

## 4. Query side

**F10. PublisherScope global scope** (`src/Scopes/PublisherScope.php:11-29`)
- **Draft restricted:** applies `onlyPublished()`, which filters on `has_been_published = true`, **not** status = published. The public therefore still sees the last published version of content that is now a draft.
- **Draft allowed:** applies `withoutQueuedDeletes()`, which filters on `should_delete = false`.
- **Tests:** `PublisherScopeTest` (10), `DraftRestrictedQueriesTest` (1).

**F11. PublisherBuilder scopes** (`src/Concerns/QueriesPublishableModels.php:22-49`)

Each scope removes `PublisherScope` first, then adds its own filter:

| Scope | Filter |
|---|---|
| `onlyPublished()` | `has_been_published = true` |
| `onlyDraft()` | `status != published` |
| `withoutQueuedDeletes()` | `should_delete = false` |
| `withQueuedDeletes()` | none (the scope is only removed) |
| `onlyQueuedDeletes()` | `should_delete = true` |

**Tests:** `DraftOnlyQueriesTest` (1), `QueuedDeleteQueriesTest` (5), `PublisherScopeTest` (2).

**F12. Draft-aware where() rewriting** (`QueriesPublishableModels.php:51-128`)
- **When draft content is allowed,** `where(col, op, val)` on one of the model's draftable columns becomes:
  `((status = published AND col op val) OR (status != published AND draft->col op val))`
- **Not rewritten:** only `where`/`orWhere` are rewritten. `whereIn`, `whereNull`, `orderBy` and the rest use the real columns.
- **Likely bug:** `where([...])` with an array throws TypeError.
- **Needs:** JSON-path `where` support in the query builder.
- **Tests:** `DraftAllowedQueriesTest` (11), `DraftRestrictedQueriesTest` (1).

## 5. HTTP

**F13. Middleware, draft_paths and preview key** (`src/Middleware/PublisherMiddleware.php:9-19`, `PublisherService.php:22-35`)
- **Alias:** `publisher`. It isn't global, and it only ever *allows* draft content.
- **Decision order:**
  1. the gate veto;
  2. whether the path matches a `draft_paths` pattern;
  3. whether the `previewKey` query parameter is truthy.
- **Tests:** `MiddlewareTest` (3), `DraftPathsTest` (1), `EnableDraftContentTest` (3).

**F14. URL rewriting** (`src/Routing/PublisherUrlGenerator.php:8-33`, `PublisherServiceProvider.php:66-96`)
- **Behaviour:** when `urls.rewrite` is on, `to()` appends `<previewKey>=true` whenever draft content is allowed.
- **Probably not covered:** `route()` and `action()`. This needs verifying.
- **Tests:** `UrlGenerationTest` (2).

## 6. Revert

**F15. revert()** (`IsPublishable.php:103-126`, `HasPublishableRelationships.php:51-70`, `SyncsPublishing.php:44-63`)

Runs in a database transaction, in this order:
1. Throw RevertException if the model was never published.
2. Fire `reverting`.
3. `refresh()` with draft content forced off.
4. Set `draft=null`, `status=published`, `should_delete=false`, and `saveQuietly()` without the publishing handlers.
5. For each pivot relation: reattach, then discard, then revert its pivot attributes.
6. Hard-delete dependents that were never published. Resume and recursively revert the rest.
7. Fire `reverted`.

**Tests:** `RevertTest` (24), `PublishedTest` (2), `SyncPublishingTest` (4).

## 7. Dependents and deferred deletion

**F16. Publishing dependents** (`SyncsPublishing.php`)
- **Setup:** the parent declares `$publishingDependents` (dot paths allowed). The child declares `$dependsOnPublishable`, naming a BelongsTo or MorphTo relation.
- **On every parent drafting and undrafting:**
  - each dependent is loaded without global scopes;
  - it's given the parent's status and saved, which cascades;
  - if the parent is now published, suspended dependents are hard-deleted.
- **Quirks:** nested paths sync only the leaf, and every parent draft save re-saves every dependent.
- **Tests:** `SyncPublishingTest` (about 7 of 20). MorphTo and nested paths are untested.

**F17. Suspension and should_delete deferred deletion** (`SyncsPublishing.php:33-35`, `:65-76`, `:114-145`)
- **Behaviour:** deleting a dependent whose parent was published but is now a draft suspends it instead (`should_delete=true`, `suspending`/`suspended` events, and delete returns false). A suspended row is hidden in draft mode but still visible publicly, and is hard-deleted when the parent publishes.
- **Manual API:** `suspend()`, `resume()`, `isSuspended()`.
- **Probable bug:** a parent that isn't Publishable.
- **Tests:** `SyncPublishingTest` (about 13), `QueuedDeleteQueriesTest` (5).

## 8. Publishable relations and pivots

The pivot table needs `has_been_published`, `should_delete` and `draft` (json) columns, and `publisher:migrations` doesn't generate them.

**F18. Defining and registering publishable relations**
- **Definition:** `publishableBelongsToMany` / `publishableMorphToMany`.
- **Registration:** a relation takes part only if it's listed in `$publishablePivottedRelations`.
- **On the parent's `published` event:** `flush()`, then `publish()`, then `publishPivotAttributes()`.
- **Depends on:** pivot-event infrastructure.

**F19. Pivot writes while the parent is drafted** (`HasPublishablePivot.php:97-388`, `:794-1011`)

| Operation | Behaviour |
|---|---|
| attach | Reattaches IDs marked `should_delete` (merging attributes into the pivot draft), skips IDs with live pivots, inserts new rows with `has_been_published=false` |
| detach | Sets `should_delete=true` |
| sync | Runs inside `Model::withoutEvents`; returns `draftAttached`/`draftUpdated`/`draftDetached`/`reattached` |
| updateExistingPivot | Merges into the pivot draft JSON |
| toggle and other variants | Inherit through attach/detach/sync |

When the parent is published or isn't publishable, writes behave normally. **Tests:** PublishablePivots (25), CustomPivots (18), MorphPivots (16), CustomMorphPivots (15), RepeatedPivotEvents (16), SyncReattachBug (1).

**F20. Pivot lifecycle operations** (`HasPublishablePivot.php:390-709`, `:1016-1078`)
- **Operations:** `flush`, `publish`, `publishPivotAttributes`, `reattach`, `discard`, `revertPivotAttributes`, `forceDetach`. Each takes `$ids` and `$touch`, and returns a count, or false when a listener halts it.

**F21. Pivot row visibility on reads**
- **Draft allowed:** `pivot.should_delete = false`.
- **Draft restricted:** `pivot.has_been_published = true`.
- **Tests:** EagerLoading (13), PublishableRelations (8).

**F22. Pivot draft attribute hydration** (`HasPublishablePivot.php:34-95`)
- **Behaviour:** always selects `pivot_<draft>`, and merges the draft over the pivot when draft content is allowed.
- **Tests:** PublishablePivotAttributes (18).

**F23. Draft-aware wherePivot family** (`HasPublishablePivot.php:1091-1346`)
- **Behaviour:** compares the effective value, `(draft->col IS NOT NULL AND draft->col op v) OR (draft->col IS NULL AND col op v)`.
- **Tests:** PublishablePivotQueries (19).

**F24. Existence-query aliasing and join safety**
- **Tests:** PivotExistenceQuery (5) and 1 morph case.

**F25. Pivot events**
- **Listener signature:** `($model, $relation, $ids, $idsAttributes)`.
- **Cancellation:** tested for pivotDraftAttaching, pivotDraftDetaching and pivotDraftSyncing.
- **Repeats:** a repeat no-op fires nothing.
- **Tests:** PublishablePivotEvents (56), RepeatedPivotEvents (16).

**F26. HasPublishablePivotAttributes** (custom pivot models)
- **Behaviour:** overlays the draft on retrieval.
- **Tests:** 9 cases, plus the custom-pivot files.

**F27. InteractsWithPublishableContent** (the non-publishable side, such as User or Tag)
- **Behaviour:** relation constraints are built with draft content off.
- **Tests:** InteractsWithPublishablePivots (6).

## 9. Tooling

**F28. Schema conflict resolution**
- **Behaviour:** on `TableChanged`, renames or drops keys inside every draft JSON on that table, via a queued job. `conflicts.queue` is a queue name, not a connection.
- **Tests:** ConflictsTest (4).

**F29. `publisher:migrations`**
- **Behaviour:** writes one migration per publishable model, adding draft/status/has_been_published/should_delete.
- **Latent bug:** a class-string versus instance type bug.
- **Tests:** 1.

**F30. `publisher:install`**
- **Behaviour:** interactive prompts.
- **Tests:** InstallationTest (5).

**F31. Exceptions**
- **Types:** `PublisherException` (the base), `DraftException` (0 tests), `RevertException` (2 tests). `PivotException` is never thrown.

**F33. Infrastructure the Rust side needs**
- An after-event hook.
- Suppressing named handlers (hush).
- Pivot events.
- Model discovery by interface and table.
- Schema-change events with renamed and dropped columns.
- An install command.

**F34. Dead code**
- `withoutPublisherPivotConstraints`.
- The pivot `hasEverBeenPublished`.
- `ResolvesKeys`.
- `ConflictType`.
- `PivotException`.
- `ignore.counts`.
- The admin-panel docs (Nova, Filament, Backpack), which have no matching code.

## 10. Where the code and docs disagree

1. Returning false from model events doesn't cancel anything.
2. A gate denial throws; there are no default gates.
3. `view-draft-content` only vetoes, and the preview parameter must be truthy.
4. Probably only `to()` gets the preview key, not `route()`.
5. Nested dependents sync only the leaf, and a parent that isn't Publishable probably errors.
6. `conflicts.queue` is a queue name, and the documented job signature is wrong.
7. `ignore.counts` is dead.
8. Creating a draft fires unpublishing, and drafting/undrafting fire on every save.
9. Publishing while draft content is restricted discards the draft.
10. `where([...])` with an array probably throws.
11. `publisher:migrations` has a type bug.
12. The README's migration example is wrong.

## 11. Suggested epics, in dependency order

| Epic | Contents | Status / needs |
|---|---|---|
| E0 Core | C1-C6 | Done |
| E1 Runtime context | F6-F8 | |
| E2 Lifecycle completion | F1, F2, F3, F5, F31 | |
| E3 Read path | F4, F10, F11, F12 | |
| E4 HTTP | F9, F13, F14 | |
| E5 Dependents and suspension | F16, F17 | |
| E6 Pivots core | F18-F22, F25 | |
| E7 Pivot querying extras | F23, F24, F26, F27 | |
| E8 Revert | F15 | The model-only part can come after E2; the full version needs E5 and E6 |
| E9 Tooling | F28-F30, F32 | |

## 12. Test files (355 cases)

**Feature:**

| File | Cases |
|---|---|
| Conflicts | 4 |
| DraftAllowedQueries | 11 |
| DraftAttributes | 16 |
| DraftJsonCasting | 9 |
| DraftOnlyQueries | 1 |
| DraftPaths | 1 |
| DraftRestrictedQueries | 1 |
| EnableDraftContent | 3 |
| Gates | 2 |
| Installation | 5 |
| Middleware | 3 |
| PropertyShadowedDraft | 3 |
| Published | 5 |
| PublisherScope | 10 |
| Publisher | 1 |
| QueuedDeleteQueries | 5 |
| Revert | 24 |
| SyncAttributesFromDraft | 7 |
| SyncPublishing | 20 |
| UrlGeneration | 2 |

**Feature/Pivots (216 in total):**

| File | Cases |
|---|---|
| InteractsWithPublishablePivots | 6 |
| PivotExistenceQuery | 5 |
| PublishableCustomMorphPivots | 15 |
| PublishableCustomPivots | 18 |
| PublishableMorphPivots | 16 |
| PublishablePivotAttributes | 18 |
| PublishablePivotEagerLoading | 13 |
| PublishablePivotEvents | 56 |
| PublishablePivotQueries | 19 |
| PublishablePivots | 25 |
| PublishableRelations | 8 |
| RepeatedPivotEvents | 16 |
| SyncReattachBug | 1 |

**Regression:**

| File | Cases |
|---|---|
| DraftAggregates | 4 |
| NullPublishedAttributes | 2 |

**Fixtures:**
- `TestCase` sets up routes with the `publisher` middleware.
- Models:
  - Post: dependent `sections`; pivots `featured`, `customFeatured`, `media`, `customMedia`
  - Section: depends on post
  - CountShadow
  - Tag and User, which use InteractsWithPublishableContent
  - CustomPivot and CustomMorphPivot
- `PivotEventTracker`.

**Untested:**
- `forceDetach`
- `publishPivotAttributes` / `revertPivotAttributes` called directly
- DraftException
- a custom workflow enum
- column-name overrides
- `urls.rewrite = false`
- the SoftDeletes exclusion
- MorphTo dependsOn
- nested dependents
- observers
- event order
