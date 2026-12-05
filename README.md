<div align="center">

<img src=".github/helix-mark.svg" alt="Helix" width="120">

<p>
  <b>QuickJS as Bedrock Dedicated Server runs it</b><br>
  The engine Helix runs Bedrock add-on scripts on, matched to BDS
</p>

[![Minecraft](https://img.shields.io/badge/minecraft-v1.26.60_(Bedrock)-black)](https://feedback.minecraft.net/hc/en-us/sections/360001186971-Release-Changelogs)
[![QuickJS](https://img.shields.io/badge/quickjs-4cc4c6c-black)](https://github.com/bellard/quickjs/commit/4cc4c6c)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Status](https://img.shields.io/badge/status-in_development-orange)](BDS.md)
[![Discord](https://img.shields.io/discord/1568071670097518763?label=discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/Fbmc69Gqr7)

</div>

## How it is checked

The same test scripts run on Bedrock Dedicated Server (BDS) 1.26.60 and 1.26.52, through a behavior
pack, and on this engine, and their output is compared line for line: Math (bit for bit), number
formatting, Date, JSON, RegExp, error messages, stack traces, property order and Promise order.
test262 is run too. No BDS code is in this repo; BDS was only used to see how its engine behaves.

## Why not the latest QuickJS?

BDS does not run the latest QuickJS. It runs an older upstream commit with changes of its own, and
scripts can see the difference: which built-ins exist, error messages, stack traces, even the last
bits of some `Math` results. For add-ons made for BDS to run on
[Helix](https://github.com/helix-bedrock/helix) unchanged and behave the same, Helix has to run the
same engine. This repo stays on the commit BDS uses and carries the same changes.

## Quick Start

```bash
make              # with the BDS changes
make CONFIG_BDS=  # plain upstream QuickJS
```

## Changes

Each change is one commit on top of upstream, behind `CONFIG_BDS`. [BDS.md](BDS.md) has the details,
and what a host must do itself to match BDS (memory limit, `console`, modules, the watchdog).

| Change | What scripts see |
|---|---|
| No `Atomics` | `Atomics` is not defined |
| No eval from source text | No global `eval`; `Function("...")` and its async and generator forms throw |
| Stack trace lines | A function's final `return` or `throw` reports the same line as BDS |
| glibc math | `exp`, `exp2`, `log`, `log2` and `pow` give the same bits as BDS |
| Out of memory | After the first out of memory error, the runtime stays in that state as BDS does |
| Stack limit | 450,000 bytes |

## Roadmap

| Part | State |
|---|---|
| Upstream commit found and BDS's changes rebuilt | ✅ done |
| Output matches BDS (except the exact stack overflow depth) | ✅ done |
| Bindings into Helix (cgo) | ⬜ next |
| The `@minecraft/*` modules on Helix | ⬜ later |

## Contributing

- **Found a difference from BDS?** Open an [issue](https://github.com/helix-bedrock/quickjs/issues)
- **Want to contribute code?** Read the [contributing guide](https://github.com/helix-bedrock/.github/blob/main/CONTRIBUTING.md)
  and the [AI policy](https://github.com/helix-bedrock/.github/blob/main/AI_POLICY.md)

## Credits

[QuickJS](https://github.com/bellard/quickjs) by **Fabrice Bellard** and **Charlie Gordon**, at commit
[`4cc4c6c`](https://github.com/bellard/quickjs/commit/4cc4c6c) (2025-04-12).

## License

MIT, as upstream QuickJS: see [LICENSE](LICENSE). Not an official Minecraft product. Not approved by
or associated with Mojang or Microsoft.
