# Kode Wiki

Kode is a small, statically typed language that compiles to one native binary.
There is no VM, no garbage collector, and no runtime to install beside it.

## Start here

- [Getting started](01-getting-started.md) — install, first program, run it.
- [Language tour](02-language-tour.md) — a guided walk through the language.
- [Tutorials](17-tutorials.md) — build a CLI tool, an HTTP server, a database app.

## Language reference

- [Syntax](03-syntax.md) — lexical rules, statements, expressions.
- [Types](04-types.md) — built-in types and declarations.
- [Control flow](05-control-flow.md) — if, while, for, match.
- [Functions](06-functions.md) — declarations, defaults, expression bodies.
- [Classes and enums](07-classes-enums.md) — classes, enums, match, interfaces.
- [Collections](08-collections.md) — lists, maps, slices, ranges.
- [Strings and memory](09-strings-memory.md) — strings, bytes, ownership, RC.
- [Optionals and errors](10-optionals-errors.md) — `?`, `none`, try/catch/throw.
- [Generics](11-generics.md) — type parameters and monomorphization.
- [Modules and imports](12-modules.md) — files, packages, `kode.toml`.
- [Testing](13-testing.md) — `test` blocks and `kode test`.
- [Concurrency](14-concurrency.md) — tasks, channels, spawn/await.
- [Standard library](15-stdlib.md) — built-in functions.
- [Tools](16-cli-tools.md) — `kode` commands.
- [FAQ](18-faq.md)
- [Glossary](19-glossary.md)

## Standard library topics

- [HTTP and networking](20-http-and-networking.md) — HTTP client, web server, TLS, Router.
- [JSON](21-json.md) — parse, build, encode JSON.
- [File system](22-file-system.md) — read, write, list directories.
- [Process and environment](23-process-and-environment.md) — exec, args, env, exit.
- [Time](24-time.md) — sleep, now_ms, time module.
- [Math](25-math.md) — math module.
- [PostgreSQL](26-database-postgresql.md) — pg module and connection pools.
- [Error codes](27-error-codes.md) — stable diagnostic codes.
- [Examples and cookbook](28-examples-and-cookbook.md) — short recipes.
- [Contributing](29-contributing.md) — how to contribute.
- [Platform support](30-platform-support.md) — supported platforms.
- [Memory model](31-memory-model.md) — reference counting and ownership.
- [Interfaces](32-interfaces.md) — interface declarations and dispatch.

## Other references

- [Spec chapters](https://github.com/ecocee/Kode/tree/main/docs/spec/) — formal language specification.
- [Cheat sheet](https://github.com/ecocee/Kode/blob/main/docs/cheatsheet.md) — one page of shapes.
- [Error codes](https://github.com/ecocee/Kode/blob/main/docs/errors/index.md) — stable diagnostic codes.
- [Roadmap](https://github.com/ecocee/Kode/blob/main/docs/ROADMAP.md) — what is coming.
- [ADR index](https://github.com/ecocee/Kode/tree/main/docs/adr/) — design decisions.