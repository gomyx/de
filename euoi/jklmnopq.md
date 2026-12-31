# tetuc

tetuc is a Python utility that inspects TLS certificates for pfs breakdown issues and returns a precise exit code.

tetuc - pfs breakdown for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tetuc sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: intermediate certificates must be sent by the server; clients rarely fetch them, while public certificate lifetimes are capped and keep getting shorter.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
tetuc [note] certificate #1: intermediate certificates must be sent by the server; client
tetuc [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
tetuc [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
tetuc [note] certificate #4: PEM bundles can hold certificates in any order, but servers 
tetuc [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
tetuc [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
tetuc [repair] certificate #7: intermediate certificates must be sent by the server; client
tetuc [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
