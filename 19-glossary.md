<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Glossary

- **RC** — reference counting.
- **MIR** — mid-level IR the compiler lowers to LLVM.
- **ADR** — architecture decision record in `docs/adr/`.
- **E0xxx** — stable error code.
- **W0xxx** — stable warning code.
- **monomorphization** — generating a separate function per concrete type.
- **optional** — a value of type `T?` that may be `none`.
- **narrowing** — treating an optional as its inner type after a none check.
- **slice** — a copy of part of a list.
- **task** — a spawned function running concurrently.
- **channel** — a typed queue for tasks.