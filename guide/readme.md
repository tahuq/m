# gusof

gusof exists because base count on HTML pages kept going wrong in our scripts.

Base count checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Setup

```sh
npm install github:tahuq/m
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx gusof sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: inline event handlers block a strict content security policy. Example two: the lang attribute affects hyphenation and screen reader voice.

## Checks

- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page.

## Example run

```
[OK] gusof page=1 inline event handlers block a strict content security policy
[OK] gusof page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] gusof page=3 relative links resolve against the base element when one is 
[FIXABLE] gusof page=4 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gusof only handles base count for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
