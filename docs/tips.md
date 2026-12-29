# biliz

Lint-style symlink watch checks for archives, implemented in Python with zero dependencies.

Symlink watch checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m biliz sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: timestamps in zip have two-second resolution and no time zone. Example two: a small archive can expand to a huge size (decompression bombs).

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[FIXABLE] biliz entry=1 timestamps in zip have two-second resolution and no time zon
[OK] biliz entry=2 a small archive can expand to a huge size (decompression bom
[WARN] biliz entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] biliz entry=4 entries with ../ in the name can write outside the target di
[WARN] biliz entry=5 the central directory at the end of a zip is the authoritati
[FIXABLE] biliz entry=6 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

biliz only handles symlink watch for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
