# hopez

Use hopez when you want thumb sort on image metadata to fail loudly in CI instead of quietly in production.

Thumb sort checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Quick start

```sh
python -m hopez sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: metadata can leak location and device details when images are shared; and separately, EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.
- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[FIXABLE] hopez tag=1 metadata can leak location and device details when images ar
[WARN] hopez tag=2 EXIF orientation means stored pixels may be rotated relative
[WARN] hopez tag=3 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] hopez tag=4 XMP and IPTC can hold conflicting values for the same field
[OK] hopez tag=5 resizing tools often drop metadata silently
[OK] hopez tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
