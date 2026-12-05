# QuickJS as Bedrock Dedicated Server runs it

Branch `bds` is upstream QuickJS (Fabrice Bellard's quickjs, commit
4cc4c6c, 2025-04-12) plus the changes needed to behave like the engine
Bedrock Dedicated Server (BDS) runs Script API add-ons on. Each change is
one commit, and all of them are behind `CONFIG_BDS` (on by default in the
Makefile; `make CONFIG_BDS=` builds plain upstream).

Everything here describes behaviour as seen from scripts and from the
host. It was checked against Linux BDS 1.26.60 and 1.26.52.

## Engine changes

| Commit | Behaviour |
|---|---|
| bds: build without Atomics | No `Atomics` global. `SharedArrayBuffer` stays. |
| bds: no global eval, no functions from source text | No global `eval`. `Function`, `AsyncFunction`, `GeneratorFunction` and `AsyncGeneratorFunction` (called or constructed, with any arguments) throw `TypeError: Function from string is not supported`. A script that sets `globalThis.eval = 0` and then calls `eval("...")` directly gets a real direct eval (the engine's own marker for eval is 0 in BDS); `undefined`, `null` or `-0` give `TypeError: not a function`. Hosts can turn both back on with `JS_SetGlobalEval()` and `JS_SetFunctionFromString()`. |
| bds: line number of a function's final return or throw | When a function ends with a `return` or `throw` that the compiler adds or keeps as the last instruction, its stack frame reports the line after the last line seen, so `Error().stack` line numbers match BDS. |
| bds: use the GLIBC_2.2.5 versions of exp, exp2, log, log2 and pow | On glibc x86-64 these use the old symbol versions BDS links to, so results are bit-identical (for example `Math.log(-1)` gives a NaN with the sign bit clear, as BDS). |
| bds: stay in the out of memory state after the first failure | After the first `InternalError: out of memory`, later allocation failures throw an empty exception (`typeof e` is `"unknown"`), and errors thrown by native functions lose their `at name (native)` stack frame. `JS_SetOutOfMemoryHandler()` tells the host once. |
| bds: 450000 byte stack limit | Native stack limit 450000 bytes instead of 1 MiB. |

Not changed, because scripts cannot see them: BDS's memory dump banner
says `QuickJS memory usage -- Win32 version`, and BDS keeps the
interrupt-check interval (10000, as upstream) in the runtime.

## Host side (not in this repo)

These come from BDS's host code, not the engine. A host that wants to
match BDS has to do them itself.

- Memory: allocations fail once script memory would pass 1.2 x
  `script-watchdog-memory-limit` megabytes (default 250, so 300,000,000
  bytes). Use `JS_SetMemoryLimit()`.
- Globals `console` (enumerable; `log`, `info`, `warn`, `error`, each with
  length 1) and `print` (length 1), both writable, enumerable and
  configurable, `print` defined after `console`.
- `console.*` and `print`: each argument converted with ToString
  (exceptions propagate: a symbol throws `TypeError: cannot convert symbol
  to string`, an object without a prototype `TypeError: toPrimitive`),
  joined by single spaces. No format specifiers (`%s` is printed as is).
  Returns `undefined`. An empty message prints nothing.
- No `setTimeout`, `queueMicrotask` or `structuredClone`.
- Module specifiers resolve against the pack's `scripts/` folder: `./a.js`
  and `a.js` are the same file, `.js` is added when missing. Errors:
  `ReferenceError: Import [a.js] not found.` and, for an unknown
  `@minecraft/*` module, `ReferenceError: Module [@minecraft/x] is
  unrecognized. If this is a Native module, did you remember to add it to
  your manifest.json?`. `import.meta` is `{}`.
- Unhandled rejections of Error objects are logged after the job queue
  drains, newest first, as `Unhandled promise rejection: <String(e)><stack
  without newlines>`; rejections with other values are not logged; a
  rejection handled later logs `Handled promise rejection: ...`.
- The watchdog treats a stack overflow (even a caught one) and running out
  of memory as critical: by default the server shuts down; with
  `script-watchdog-enable-shutdown=false`, running out of memory stops the
  add-on's scripts at the end of the tick.

## Checking

Differential tests ran the same script on BDS (as a behavior pack, output
through `console.log`) and on this engine: every built-in's properties,
descriptors and `Function.prototype.toString`, about 400 `Math` inputs
compared bit for bit, number/string conversion, `Date` (local time zone
included), JSON, RegExp, error messages and stack traces, property order,
Promise job order, eval policy and out-of-memory behaviour. Everything
matches except the exact recursion depth at which a stack overflow is
thrown: it depends on how much native stack each interpreter frame uses,
which depends on the compiler and differs between BDS versions too (BDS
1.26.60: 451 calls, 1.26.52: 344, this build: about 435).

test262 (tc39/test262 at afc3d1b, 2025-04-10, with upstream's
tests/test262.patch, `run-test262 -a`, the `Atomics` feature skipped, and
the test runner turning global eval and functions from source text back on
for this build): 18 of 40087 tests fail, the same 18 tests as plain
upstream 4cc4c6c.

Build the same way BDS does to keep numbers identical: clang, x86-64 without
FMA (`-mno-fma`, the default for plain x86-64), dynamic glibc libm.
