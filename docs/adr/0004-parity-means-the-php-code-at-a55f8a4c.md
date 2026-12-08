# Parity means the PHP code at `a55f8a4c`

The port targets the behaviour of plank/publisher's code at commit `a55f8a4c03b92a5783c18b443615aa86d3c2b04f`, not its README. Where the code and docs disagree, the code wins. Where the docs promise more than the code does, the gap is a design question for the port, not something parity requires. PHP bugs are fixed rather than reproduced, and the PHP dead code (`withoutPublisherPivotConstraints`, the pivot `hasEverBeenPublished`, `ResolvesKeys`, `ConflictType`, `PivotException`, `ignore.counts`) isn't ported. The interactive `publisher:install` prompts and the admin-panel docs are out of scope.

Parity is proven test-first. Each PHP Pest case is ported as a Rust test named after it, and each case is ledgered as ported, changed or dropped. There's no PHP oracle and there are no golden fixtures.
