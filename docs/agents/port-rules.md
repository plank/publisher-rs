# Port rules

These are the standing conventions for porting plank/publisher to the `plank-publisher` crate. Design decisions live in `docs/adr/`. These rules cover how the work is done.

## Framework

- Build on laravel-rust's documented public API ([ADR 0005](../adr/0005-documented-public-laravel-rust-api-only.md)).
- When public-only is costly, set out each route (public-only, hidden item, `[patch]`, upstream ask) with its cost, then stop for the maintainer's decision.
- Filing upstream issues is the maintainer's call.

## Parity

- The target is the PHP code at `a55f8a4c` ([ADR 0004](../adr/0004-parity-means-the-php-code-at-a55f8a4c.md)).
- Feature ids (F1–F34) and capability decisions (1–10) refer to `docs/research/php-publisher-inventory.md` and `docs/research/laravel-rust-capabilities.md`.
- Work test-first. Port each PHP Pest case as a Rust test named after it, and record it in the case ledger as ported, changed or dropped.

## Drivers

- The crate supports SQLite, MySQL and Postgres.
- Tests and CI run on SQLite only.

## Code

- Use edition 2024 with MSRV 1.99. Code passes `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings`.
- Express intent through names, types and small functions. Source files, library and tests alike, contain no `//` comments.
- Document every public item with idiomatic `///` rustdoc (`//!` for the crate and its modules), each with a runnable doctest example.
- Enable `#![warn(missing_docs)]`, and deny broken intra-doc links.
- Private items carry no docs.
- Use the vocabulary in `GLOSSARY.md` for type, function and test names.

## History

- `0.x` is the trunk and default branch ([ADR 0006](../adr/0006-releases-follow-laravel-rust-major-versions.md)). Keep its history clean: one coherent commit per change.
- The learning sandbox in `~/learning/rust-laravel-crates/sandbox` is reference-only. Re-derive code from the ADRs and the ported tests, so the sandbox's files and history stay out of this repo.
