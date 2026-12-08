# Documented public laravel-rust API only

Publisher uses only laravel-rust's documented public API: items re-exported by the `laravel` crate that aren't `#[doc(hidden)]` or `__`-prefixed. Hidden items, a `[patch]` of the framework, or an upstream change are considered only when the public-only route would go far out of the way, for example where laravel-rust has no global scopes, no after-write hooks or no pivot events. Even then, the maintainer decides case by case after seeing the cost of each route. An agent never picks one silently.

## Considered Options

- **Patching the framework wherever it's convenient:** each patch has to be checked against every laravel-rust release, and apps would inherit a fork.
