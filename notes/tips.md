# wecop

wecop exists because fallback score on locale identifiers kept going wrong in our scripts.

Fallback score checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Quick start

```sh
python -m wecop sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Number formatting swaps comma and period between locales. That alone justifies a check. Add the fact that sorting order depends on locale, not on code point order.

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Fallback chains decide what a user sees when a translation is missing.
- Plural rules vary: some languages have six plural forms.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[OK] wecop locale=1 number formatting swaps comma and period between locales
[WARN] wecop locale=2 sorting order depends on locale, not on code point order
[FIXABLE] wecop locale=3 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] wecop locale=4 fallback chains decide what a user sees when a translation i
[OK] wecop locale=5 plural rules vary: some languages have six plural forms
[OK] wecop locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] wecop locale=7 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
