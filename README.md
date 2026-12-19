# Rattle Awesome [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

An independently curated list of tools and projects for [Anthropic's Rattle](https://github.com/anthropics/rattle), a Rust-like research language for programs with machine-checked contracts. **Unofficial; not affiliated with Anthropic.**

> [!CAUTION]
> Rattle is a research preview, described by its authors as unmaintained and not security-audited. Projects listed here have not been independently built, proof-checked, or audited by this list's maintainers. A repository's claims about proofs, performance, or production readiness are its own.

## Contents

- [Tools for Rattle](#tools-for-rattle)
- [Ten selected projects built with Rattle](#ten-selected-projects-built-with-rattle)
- [Official resources](#official-resources)
- [Contributing](#contributing)

## Tools for Rattle

- **[Rattle Anything](https://github.com/KotalaKishanReddy/rattle-anything)** — Local MCP server and CLI for recording existing Rust behavior, scaffolding a separate Rattle port, and gating comparison on a full build, tests, and exact replay. **A tool for Rattle, not written in Rattle.** Its real-Rattle integration has not yet been run.

## Ten selected projects built with Rattle

Selected for accessible Rattle `.rt` source and a clearly described purpose, **not ranked by quality, popularity, formal assurance, or maturity**. Entries are linked to the relevant source so readers can inspect what actually uses Rattle. Inclusion does not mean we verified a build or a proof. The first three are official examples; the others are independent projects.

### Official examples

1. **[Expression compiler](https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc)** — Compiles a small arithmetic-and-bitwise language to x86 Linux executables; [Rattle entry point](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/cli/src/main.rt). Upstream describes a correctness proof against its x86 model.
2. **[zlib compressor and decompressor](https://github.com/anthropics/rattle/tree/main/rattle/examples/zlib)** — Rattle implementations of RFC 1950/1951 compression and decompression, including optimized variants; [source](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/compress/src/main.rt). Upstream describes proofs against a reference decoder.
3. **[Ray tracer](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer)** — Direct and optimized renderers with a [Rattle executable](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer/claim/src); upstream describes proofs against a rendering specification.

### Independent projects

4. **[rattlesnake](https://github.com/BastianMIllan/rattlesnake)** — Solana sBPF interpreter and verifier with [Rattle VM source](https://github.com/BastianMIllan/rattlesnake/blob/main/vm/src/lib.rt). The author's proof and Agave-comparison claims are not independently checked here.
5. **[rattle-sha256sum](https://github.com/quantumkets385/rattle-sha256sum)** — SHA-256 command-line program with a [Rattle core](https://github.com/quantumkets385/rattle-sha256sum/blob/main/crate/sha256/src/lib.rt); the repository documents its claimed proof scope and test vectors.
6. **[Sculta](https://github.com/ShuaixinHuang/sculta-rattle)** — 3D modeling and mesh-export toolkit with a [Rattle entry point](https://github.com/ShuaixinHuang/sculta-rattle/blob/main/src/main.rt) alongside tools in other languages.
7. **[Rattle Grid](https://github.com/dalangdalang934/rattle-grid)** — Offline fixed-point price-grid planner with a [Rattle kernel](https://github.com/dalangdalang934/rattle-grid/blob/main/src/grid.rt). Its Rust preview is not a Rattle proof.
8. **[Rattle Risk](https://github.com/dalangdalang934/rattle-risk)** — Offline position-sizing and risk calculations with a [Rattle sizing kernel](https://github.com/dalangdalang934/rattle-risk/blob/main/src/sizing.rt). Its contracts do not cover the entire financial model.
9. **[Rattle AMM](https://github.com/dalangdalang934/rattle-amm)** — Offline constant-product swap and liquidity calculations with a [Rattle invariant kernel](https://github.com/dalangdalang934/rattle-amm/blob/main/src/invariant.rt); not an on-chain protocol.
10. **[Rattle Base32](https://github.com/dalangdalang934/rattle-base32)** — Base32 decoding and TOTP truncation example with [Rattle bounds contracts](https://github.com/dalangdalang934/rattle-base32/blob/main/src/trunc.rt). Its README reports local Rust preview tests, not a native Rattle proof run.

## Official resources

- [Rattle source and overview](https://github.com/anthropics/rattle)
- [Language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
- [Building from source](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source)
- [AnTT proof assistant](https://github.com/anthropics/rattle/tree/main/antt)

## Contributing

Suggest a project in an issue or pull request with a link to its Rattle `.rt` source, a one-sentence description, and a candid build/proof status. Tools *for* Rattle that are not written in it belong in the tooling section, not the built-with list. Please exclude unrelated projects also named “Rattle” (the R data-mining app, EVM analyzer, Rattler package manager, etc.). We prioritize inspectable source and accurate claims over filling a quota.

**Checked:** 20 December 2026. Links and upstream claims may change; review each project before relying on it.

## License

[MIT](LICENSE) for this list's original text. Linked projects retain their own licenses.
