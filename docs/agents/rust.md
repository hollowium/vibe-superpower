# Rust

Defaults for new projects: stable toolchain, latest edition, Cargo.

- Format: `cargo fmt --check`
- Lint: `cargo clippy --all-targets --all-features -- -D warnings`
- Tests: `cargo test`. Benchmarks: `criterion`.
- Return `Result`; use `?`. No `unwrap` or `expect` on recoverable errors outside tests.
- Errors: `thiserror` in libraries, `anyhow` in applications.
- Logging: `tracing`.
- Borrow instead of cloning when it stays readable.
- Avoid `unsafe`. If required, keep it small and add a `// SAFETY:` comment.
- Commit `Cargo.lock`.
