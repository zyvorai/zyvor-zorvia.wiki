# Contributing

Source of truth: `CONTRIBUTING.md`, `DEVELOPMENT.md` and `docs/develop.md` in the repo.

## Build and test

```bash
make help
make build        # debug build
make release
make test
make ci           # fmt-check, clippy, tests
make tui
```

Manual equivalents from CONTRIBUTING.md:

```bash
RUST_MIN_STACK=8388608 cargo test
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
```

Rust 1.89+ is required (MSRV). The web console in `web/` has its own npm tooling (Vite, ESLint, Playwright e2e under `web/e2e`).

## Process

1. Fork, create a feature branch.
2. Make changes with tests and doc updates.
3. Run `make ci`.
4. Open a pull request. Repo CI includes a PR-title check, so follow the conventional style seen in history (`fix(...)`, `chore:`, `docs:`).

## CI

Workflows in `.github/workflows/` cover clippy, rustfmt, MSRV, cargo-audit/deny, CodeQL, Helm lint, kubeconform, web tests, and a heavier kind + KubeVirt smoke test (`e2e-kubevirt.yml`, manual or weekly). `tests/e2e/guest.sh` runs a real-guest scenario against a lab cluster.

## Limits

I did not run the build or tests while writing this wiki.
