# qukox

Lint-style boundary summary checks for media types, implemented in TypeScript with zero dependencies.

Boundary summary checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Quick start

```sh
npx qukox sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: application/octet-stream is the safe default for unknown binary data; and separately, type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:tahuq/m
```

Zero dependencies; requires Node 20 or newer.

## Checks

- File extensions map to types differently across operating systems.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Multipart boundaries must not appear inside any part body.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads types incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[WARN] qukox type=1 application/octet-stream is the safe default for unknown bin
[WARN] qukox type=2 type and subtype are case-insensitive, parameter values may 
[FIXABLE] qukox type=3 file extensions map to types differently across operating sy
[FIXABLE] qukox type=4 browsers sniff content and may ignore a declared type unless
[WARN] qukox type=5 multipart boundaries must not appear inside any part body
[OK] qukox type=6 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qukox only handles boundary summary for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
