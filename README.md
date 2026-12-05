# QuickJS for Helix

The JavaScript engine [Helix](https://github.com/helix-bedrock/helix) runs Minecraft Bedrock
add-on scripts (the Script API, `@minecraft/server` and friends) on, so add-ons made for Bedrock
Dedicated Server (BDS) run on Helix unchanged and behave the same.

## Why not the latest QuickJS

BDS does not run the latest QuickJS. It runs its own copy of an older upstream commit, with
changes of its own. Scripts can see the difference: which built-ins exist, error messages, stack
traces, even the last bits of some `Math` results. For add-ons to behave exactly as on BDS, Helix
has to run the same engine, so this repository stays on the commit BDS uses and carries the same
changes.

## Base

Fabrice Bellard's [QuickJS](https://github.com/bellard/quickjs), commit
[`4cc4c6c`](https://github.com/bellard/quickjs/commit/4cc4c6c) (2025-04-12). Checked against
Linux BDS 1.26.52 and 1.26.60.

## Changes

Each change is one commit on top of the base, behind `CONFIG_BDS`:

- No `Atomics`.
- No global `eval`, and no functions made from source text (`Function("...")` and its async and
  generator forms throw).
- A function's final `return` or `throw` reports the same stack trace line number as BDS.
- `exp`, `exp2`, `log`, `log2` and `pow` use the same glibc versions as BDS, so results match bit
  for bit.
- After the first out of memory error, the runtime stays in that state as BDS does.
- A 450,000 byte stack limit.

[BDS.md](BDS.md) describes each change in detail, and what a host must do itself to match BDS
(memory limit, `console`, module loading, the watchdog).

## Build

```sh
make            # with the BDS changes
make CONFIG_BDS= # plain upstream QuickJS
```

## License

MIT, as upstream QuickJS. See [LICENSE](LICENSE).
