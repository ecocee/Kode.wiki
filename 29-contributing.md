<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Contributing

## In this article

- [Getting the source](#getting-the-source)
- [Before you change code](#before-you-change-code)
- [Style](#style)
- [Tests](#tests)
- [Pull requests](#pull-requests)

Kode is developed in the open. Contributions are welcome.

## Getting the source

```
git clone https://github.com/ecocee/Kode.git
cd Kode
cargo build --workspace
cargo test -p kode-cli
```

## Before you change code

- Read the relevant ADR in `docs/adr/` before changing a design decision.
- One major change per branch/PR; semantic changes need an ADR.
- Keep clippy clean: `cargo clippy --workspace`.
- Never commit or push to `main`; use a feature branch.
- Commits need `git commit -s`.

## Style

- Rust code: run `cargo fmt`.
- Docs: plain Markdown, short sentences, one idea per sentence.
- No AI dependency in compiler or runtime.

## Tests

- Run `cargo test -p kode-cli` for the CLI suite.
- Add a test when you fix a bug or add a feature.
- Do not weaken assertions to make a test pass.

## Pull requests

- Open a PR against `main`.
- Describe what changed and why.
- CI must be green; macOS runner capacity issues are infra, not code.
