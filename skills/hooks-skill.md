# Xahau Hooks Skill

**The companion inspector for Xahau Hooks.** Point it at any
account and it lists the installed Hooks from the ledger, decodes
what triggers each one (via the HookDefinition entry, where that
data actually lives), identifies each against the
[Known-Hooks Registry](../registry.md), and explains in plain
language what a hook can and cannot do to the account it rides on.

- Repo: https://github.com/terramike/xahau-hooks-skill
- Current release: v0.1.0 (139/139 tests)
- Commands: `inspect`, `verify`, `explain`, `registry`,
  `scaffold`, `build`
- Development: a testnet-only install tool that hard-refuses any
  other network in code. **No mainnet installs in this skill,
  ever.**
- Distribution rule: hooks travel as C source + hashes. The repo
  contains no compiled `.wasm` binaries; builds happen locally and
  are verified against the recorded hashes.

Complementary work we build on and link to: XRPDomains'
[xahau-hooks-dev](https://github.com/XRPDomains/xahau-hooks-dev)
(a deep development skill — mock runtime, guard diagnostics,
artifact provenance) and the official
[Hooks Builder](https://builder.xahau.network).
