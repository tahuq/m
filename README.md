# nebug

A tiny Python checker: case guard for INI and config files, readable in one sitting.

Case guard checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## The problem

Edge cases drive this project. Example one: section names may or may not be case-sensitive. Example two: inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m nebug sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Line continuation with leading whitespace is a Python configparser feature.
- Repeated keys either override, append or raise, depending on the library.
- Keys outside any section are accepted by some parsers and rejected by others.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[FIXABLE] nebug setting=1 section names may or may not be case-sensitive
[OK] nebug setting=2 inline comments after a value are part of the value for some
[FIXABLE] nebug setting=3 there is no INI standard; every parser picks its own comment
[WARN] nebug setting=4 line continuation with leading whitespace is a Python config
[OK] nebug setting=5 repeated keys either override, append or raise, depending on
[WARN] nebug setting=6 keys outside any section are accepted by some parsers and re
[OK] nebug setting=7 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
