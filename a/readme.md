# cages

cages exists because entry summary on archives kept going wrong in our scripts.

Entry summary checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m cages sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: a small archive can expand to a huge size (decompression bombs); and separately, the central directory at the end of a zip is the authoritative index.

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A small archive can expand to a huge size (decompression bombs). The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[WARN] cages entry=1 a small archive can expand to a huge size (decompression bom
[OK] cages entry=2 the central directory at the end of a zip is the authoritati
[WARN] cages entry=3 entries with ../ in the name can write outside the target di
[OK] cages entry=4 timestamps in zip have two-second resolution and no time zon
[OK] cages entry=5 tar stores Unix permissions and owners that zip usually does
[OK] cages entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] cages entry=7 a small archive can expand to a huge size (decompression bom
[OK] cages entry=8 the central directory at the end of a zip is the authoritati
[FIXABLE] cages entry=9 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
