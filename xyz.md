# nufic

Lint-style multipart score checks for media types, implemented in TypeScript with zero dependencies.

Multipart score checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## The problem

What goes wrong in practice: file extensions map to types differently across operating systems; and separately, application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/m
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nufic sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Multipart boundaries must not appear inside any part body.
- Parameters like charset are part of the media type and change its meaning.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[WARN] nufic type=1 file extensions map to types differently across operating sy
[FIXABLE] nufic type=2 application/octet-stream is the safe default for unknown bin
[FIXABLE] nufic type=3 type and subtype are case-insensitive, parameter values may 
[WARN] nufic type=4 multipart boundaries must not appear inside any part body
[WARN] nufic type=5 parameters like charset are part of the media type and chang
[FIXABLE] nufic type=6 browsers sniff content and may ignore a declared type unless
[OK] nufic type=7 file extensions map to types differently across operating sy
[WARN] nufic type=8 application/octet-stream is the safe default for unknown bin
[FIXABLE] nufic type=9 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
