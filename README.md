# xojih

Use xojih when you want header guard on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Header guard checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/m/releases) and [wiki](https://github.com/tahuq/m/wiki)

## Quick start

```sh
python -m xojih sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

The payload is only encoded, not encrypted, unless it is a JWE. That alone justifies a check. Add the fact that base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/tahuq/m
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Alg none must be rejected, or anyone can forge a token.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[OK] xojih token=1 the payload is only encoded, not encrypted, unless it is a J
[OK] xojih token=2 base64url drops padding, so standard base64 decoders may fai
[OK] xojih token=3 HS256 and RS256 confusion lets a public key be used as an HM
[OK] xojih token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] xojih token=5 alg none must be rejected, or anyone can forge a token
[WARN] xojih token=6 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xojih only handles header guard for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
