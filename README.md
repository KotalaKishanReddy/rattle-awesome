# Rattle Awesome [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

An independently curated list of tools and projects for [Anthropic's Rattle](https://github.com/anthropics/rattle), a Rust-like research language for programs with machine-checked contracts. **Unofficial; not affiliated with Anthropic.**

> [!CAUTION]
> Rattle is a research preview, described by its authors as unmaintained and not security-audited. Projects listed here have not been independently built, proof-checked, or audited by this list's maintainers. A repository's claims about proofs, performance, or production readiness are its own.

## Contents

- [Tools for Rattle](#tools-for-rattle)
- [Six selected projects built with Rattle](#six-selected-projects-built-with-rattle)
- [Official resources](#official-resources)
- [Contributing](#contributing)

## Tools for Rattle

- **[Rattle Anything](https://github.com/KotalaKishanReddy/rattle-anything)** — Local MCP server and CLI for recording existing Rust behavior, scaffolding a separate Rattle port, and gating comparison on a full build, tests, and exact replay. **A tool for Rattle, not written in Rattle.** Its real-Rattle integration has not yet been run.

## Six selected projects built with Rattle

Selected for accessible Rattle `.rt` source, a clearly described purpose, and **more than 50 GitHub stars on the containing repository** at the time of inclusion. These six examples come from four qualifying repositories; the first three share Anthropic's repository. **Not ranked by quality, popularity, formal assurance, or maturity.** Inclusion does not mean we verified a build or a proof. Star counts can change, and stars are not evidence of correctness.

### Official examples

1. **[Expression compiler](https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc)** — Compiles a small arithmetic-and-bitwise language to x86 Linux executables; [Rattle entry point](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/cli/src/main.rt). Upstream describes a correctness proof against its x86 model.
2. **[zlib compressor and decompressor](https://github.com/anthropics/rattle/tree/main/rattle/examples/zlib)** — Rattle implementations of RFC 1950/1951 compression and decompression, including optimized variants; [source](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/compress/src/main.rt). Upstream describes proofs against a reference decoder.
3. **[Ray tracer](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer)** — Direct and optimized renderers with a [Rattle executable](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer/claim/src); upstream describes proofs against a rendering specification.

### Independent projects

4. **[Bob](https://github.com/Bndrwe/bob)** — 3D modeling and rendering engine for AI agents with a [Rattle entry point](https://github.com/Bndrwe/bob/blob/main/src/main.rt). Its regular build skips proofs; the repository documents a separate proved target.
5. **[andrewframes](https://github.com/Bndrwe/andrewframes)** — Motion-graphics renderer driven by a scene file, with a [Rattle entry point](https://github.com/Bndrwe/andrewframes/blob/main/af/src/main.rt).
6. **[OpenTick](https://github.com/RitOnchain/opentick)** — Self-hosted market charting and replay application with a [Rattle server](https://github.com/RitOnchain/opentick/blob/main/crates/server/src/main.rt).

## Official resources

- [Rattle source and overview](https://github.com/anthropics/rattle)
- [Language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
- [Building from source](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source)
- [AnTT proof assistant](https://github.com/anthropics/rattle/tree/main/antt)

## Contributing

Suggest a project in an issue or pull request with a link to its Rattle `.rt` source, a one-sentence description, a candid build/proof status, and a link showing the containing repository has **at least 51 GitHub stars**. Rattle Anything is the sole star-count exception; tools *for* Rattle that are not written in it belong in the tooling section, not the built-with list. Please exclude unrelated projects also named “Rattle” (the R data-mining app, EVM analyzer, Rattler package manager, etc.). We prioritize inspectable source and accurate claims over filling a quota.

**Checked:** 20 December 2026. Links and upstream claims may change; review each project before relying on it.

## License

[MIT](LICENSE) for this list's original text. Linked projects retain their own licenses.
