<p align="center">
  <img src="banner.svg" alt="Kode" width="640" />
</p>

<p align="center">
  <a href="https://github.com/ecocee/Kode/blob/main/LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-blue.svg"></a>
  <a href="https://github.com/ecocee/Kode/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ecocee/Kode?style=social"></a>
  <a href="https://github.com/ecocee/Kode/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/ecocee/Kode"></a>
  <a href="https://github.com/ecocee/Kode/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/ecocee/Kode"></a>
</p>

# Kode

## In this article

- [Start here](#start-here)
- [Language reference](#language-reference)
- [Standard library topics](#standard-library-topics)
- [Other references](#other-references)

Kode is a small, statically typed language that compiles to one native binary.
There is no VM, no garbage collector, and no runtime to install beside it.

```sh
curl -fsSL https://raw.githubusercontent.com/ecocee/Kode/main/setup.sh | sh
```

## Start here

- [Getting started](01-getting-started) — install, first program, run it.
- [Language tour](02-language-tour) — a guided walk through the language.
- [Tutorials](17-tutorials) — build a CLI tool, an HTTP server, a database app.

## Language reference

- [Syntax](03-syntax) — lexical rules, statements, expressions.
- [Types](04-types) — built-in types and declarations.
- [Control flow](05-control-flow) — if, while, for, match.
- [Functions](06-functions) — declarations, defaults, expression bodies.
- [Classes and enums](07-classes-enums) — classes, enums, match, interfaces.
- [Collections](08-collections) — lists, maps, slices, ranges.
- [Strings and memory](09-strings-memory) — strings, bytes, ownership, RC.
- [Optionals and errors](10-optionals-errors) — `?`, `none`, try/catch/throw.
- [Generics](11-generics) — type parameters and monomorphization.
- [Modules and imports](12-modules) — files, packages, `kode.toml`.
- [Testing](13-testing) — `test` blocks and `kode test`.
- [Concurrency](14-concurrency) — tasks, channels, spawn/await.
- [Standard library](15-stdlib) — built-in functions.
- [Tools](16-cli-tools) — `kode` commands.
- [FAQ](18-faq)
- [Glossary](19-glossary)

## Standard library topics

- [HTTP and networking](20-http-and-networking) — HTTP client, web server, TLS, Router.
- [JSON](21-json) — parse, build, encode JSON.
- [File system](22-file-system) — read, write, list directories.
- [Process and environment](23-process-and-environment) — exec, args, env, exit.
- [Time](24-time) — sleep, now_ms, time module.
- [Math](25-math) — math module.
- [PostgreSQL](26-database-postgresql) — pg module and connection pools.
- [Error codes](27-error-codes) — stable diagnostic codes.
- [Examples and cookbook](28-examples-and-cookbook) — short recipes.
- [Contributing](29-contributing) — how to contribute.
- [Platform support](30-platform-support) — supported platforms.
- [Memory model](31-memory-model) — reference counting and ownership.
- [Interfaces](32-interfaces) — interface declarations and dispatch.

## Other references

- [Spec chapters](https://github.com/ecocee/Kode/tree/main/docs/spec/) — formal language specification.
- [Cheat sheet](https://github.com/ecocee/Kode/blob/main/docs/cheatsheet.md) — one page of shapes.
- [Error codes](https://github.com/ecocee/Kode/blob/main/docs/errors/index.md) — stable diagnostic codes.
- [Roadmap](https://github.com/ecocee/Kode/blob/main/docs/ROADMAP.md) — what is coming.
- [ADR index](https://github.com/ecocee/Kode/tree/main/docs/adr/) — design decisions.