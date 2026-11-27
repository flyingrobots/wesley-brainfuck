# Contributing

This is a small example maintained by one person. Issues and pull requests are welcome.

## Before you open a pull request

Run the same checks CI runs:

```sh
cargo fmt --check
cargo clippy --all-targets --locked
cargo test --locked
```

Clippy runs with every lint group set to deny (`all`, `pedantic`, `nursery`, `cargo`), as configured in `Cargo.toml`. Fix the code rather than adding an `allow`, unless the lint cannot be fixed in this crate, and then say why next to the `allow`.

Write the test first and watch it fail for the reason you expect. Add a `CHANGELOG.md` entry for anything a user could notice.

## Git hooks

The hooks in `scripts/hooks/` run formatting and lints before a commit and the tests before a push:

```sh
git config --local core.hooksPath scripts/hooks
```

## License

By contributing, you agree that your contributions are licensed under the Apache License 2.0.
