# Publisher

Publisher lets content be edited as a draft while its last published version stays live, then publishes the draft when it's ready.

## Language

### Content

**Publishable model**:
A model whose content moves between draft and published states under publisher's control.
_Avoid_: versioned model, revisionable model

**Draftable field**:
A field of a publishable model whose edits go into the draft while the model is unpublished.
_Avoid_: publishable attribute

**Live value**:
The value of a draftable field that the public sees.
_Avoid_: published value, published attribute, original

**Draft**:
The pending edits to a publishable model's draftable fields, held beside the live values until the model is published.
_Avoid_: working copy, revision, unpublished changes

### Status

**Workflow**:
The set of states a publishable model's status can take. Exactly one of them is the published state.
_Avoid_: status enum, lifecycle

**Status**:
The current workflow state of a publishable model.
_Avoid_: state, stage

**Published**:
Describes a model whose status is the workflow's published state.
_Avoid_: live (for status), active

**Unpublished**:
Describes a model whose status is any state other than the published state.
_Avoid_: draft (for status), inactive

**Has been published**:
Whether a model has been published at least once, which makes it eligible for revert.
_Avoid_: was published, ever published

### Operations

**Publish**:
Saving a model with the published status, which makes its draft the live values.
_Avoid_: release, go live

**Unpublish**:
Saving a published model with an unpublished status.
_Avoid_: retract, take down

**Revert**:
Discarding a model's draft so it returns to its live values and the published status.
_Avoid_: discard, rollback, undo

**Dependent**:
A publishable model whose status follows a parent model's, so it is drafted and published along with its parent.
_Avoid_: child, nested publishable

**Suspension**:
The deferred deletion of a dependent whose parent has been published but is currently unpublished. The dependent stays live until the parent publishes.
_Avoid_: soft delete, queued delete

### Reading

**Draft mode**:
Whether reads in the current request, job or test see drafts instead of live values.
_Avoid_: draft content allowed, preview mode

**Draft path**:
A request path pattern under which draft mode is turned on.
_Avoid_: admin route, preview route

**Preview key**:
The query parameter that turns on draft mode for a single request.
_Avoid_: preview token, draft flag

### Relations

**Publishable relation**:
A many-to-many relation whose pivot rows are attached, detached and updated as part of the draft while the parent is unpublished.
_Avoid_: draft relation, publishable pivot

### Tooling

**Schema conflict**:
A column renamed or dropped while drafts still hold values under its old name.
_Avoid_: stale draft, orphaned key
