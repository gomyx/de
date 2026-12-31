# ratoh

ratoh checks TLS certificates for pkcs12 sample problems and prints a short, stable report you can diff in CI.

ratoh - pkcs12 sample for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

Background. Public certificate lifetimes are capped and keep getting shorter. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m ratoh sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
ratoh [pass] certificate #1: public certificate lifetimes are capped and keep getting sho
ratoh [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
ratoh [repair] certificate #3: intermediate certificates must be sent by the server; client
ratoh [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
ratoh [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
ratoh [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
ratoh [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
ratoh [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
