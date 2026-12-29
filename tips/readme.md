# mokif

mokif exists because thumb fix on image metadata kept going wrong in our scripts.

Thumb fix checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## The problem

Edge cases drive this project. Example one: EXIF date-times have no time zone unless the offset tags are present. Example two: resizing tools often drop metadata silently.

## Quick start

```sh
python -m mokif sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- Metadata can leak location and device details when images are shared.
- XMP and IPTC can hold conflicting values for the same field.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[WARN] mokif tag=1 EXIF date-times have no time zone unless the offset tags are
[OK] mokif tag=2 resizing tools often drop metadata silently
[WARN] mokif tag=3 EXIF orientation means stored pixels may be rotated relative
[WARN] mokif tag=4 metadata can leak location and device details when images ar
[OK] mokif tag=5 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mokif only handles thumb fix for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
