# gilup

I wrote gilup after the third time subtable sample in TOML files broke a release; it is one Python file.

gilup - subtable sample for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Running it

```sh
python -m gilup sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
gilup [repair] table #1: a table cannot be defined twice, even with the same keys
gilup [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
gilup [repair] table #3: dotted keys and table headers can define the same table in c
gilup [note] table #4: local date-times carry no offset and are easy to misread as 
gilup [pass] table #5: integers are 64-bit, so larger values must be strings
gilup [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gilup only handles subtable sample for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
