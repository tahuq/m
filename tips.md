# behaq

Lint-style copyright lint checks for image metadata, implemented in Python with zero dependencies.

Copyright lint checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Quick start

```sh
python -m behaq sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: XMP and IPTC can hold conflicting values for the same field; and separately, resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- Metadata can leak location and device details when images are shared.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared.

## Example run

```
[WARN] behaq tag=1 XMP and IPTC can hold conflicting values for the same field
[WARN] behaq tag=2 resizing tools often drop metadata silently
[OK] behaq tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] behaq tag=4 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] behaq tag=5 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] behaq tag=6 metadata can leak location and device details when images ar
[WARN] behaq tag=7 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
