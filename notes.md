# dufaw

Use dufaw when you want accept report on media types to fail loudly in CI instead of quietly in production.

Accept report checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## The problem

What goes wrong in practice: browsers sniff content and may ignore a declared type unless nosniff is set; and separately, application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/m
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx dufaw sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.
- Multipart boundaries must not appear inside any part body.
- File extensions map to types differently across operating systems.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems.

## Example run

```
[WARN] dufaw type=1 browsers sniff content and may ignore a declared type unless
[OK] dufaw type=2 application/octet-stream is the safe default for unknown bin
[WARN] dufaw type=3 type and subtype are case-insensitive, parameter values may 
[WARN] dufaw type=4 parameters like charset are part of the media type and chang
[FIXABLE] dufaw type=5 multipart boundaries must not appear inside any part body
[OK] dufaw type=6 file extensions map to types differently across operating sy
[WARN] dufaw type=7 browsers sniff content and may ignore a declared type unless
[OK] dufaw type=8 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
