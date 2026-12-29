# xucoj

Lint-style organizer scan checks for calendar files, implemented in TypeScript with zero dependencies.

Organizer scan checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Setup

```sh
npm install github:tahuq/m
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx xucoj sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: UID collisions make clients merge unrelated events; and separately, VTIMEZONE blocks can disagree with the current IANA rules.

## Checks

- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UID collisions make clients merge unrelated events. VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times. Recurrence rules with time zones expand differently across DST changes.

## Example run

```
[OK] xucoj event=1 UID collisions make clients merge unrelated events
[WARN] xucoj event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] xucoj event=3 lines longer than 75 octets must be folded
[OK] xucoj event=4 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] xucoj event=5 all-day events use DATE values, not midnight date-times
[WARN] xucoj event=6 recurrence rules with time zones expand differently across D
[OK] xucoj event=7 UID collisions make clients merge unrelated events
[OK] xucoj event=8 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xucoj only handles organizer scan for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
