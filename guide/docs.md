# kagab

kagab validates UUIDs and IDs for hex trace and reports problems in a stable, sortable format.

Hex trace checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## The problem

Edge cases drive this project. Example one: the nil UUID (all zeros) often slips through validation. Example two: UUID version 7 is time-ordered, version 4 is random.

## Quick start

```sh
npx kagab sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.
- ULIDs use Crockford base32 and sort lexically by time.
- Some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:tahuq/m
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[OK] kagab identifier=1 the nil UUID (all zeros) often slips through validation
[OK] kagab identifier=2 UUID version 7 is time-ordered, version 4 is random
[OK] kagab identifier=3 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] kagab identifier=4 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] kagab identifier=5 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] kagab identifier=6 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kagab only handles hex trace for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
