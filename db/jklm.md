# qazas

qazas exists because outbox outline on email addresses and headers kept going wrong in our scripts.

qazas - outbox outline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qazas sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted.

## Sample output

```
qazas [note] address #1: the local part is case-sensitive by spec but almost never in
qazas [pass] address #2: plus addressing (user+tag) is supported by many providers bu
qazas [note] address #3: internationalized addresses need SMTPUTF8 support end to end
qazas [repair] address #4: header lines must be folded under 998 characters
qazas [pass] address #5: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qazas only handles outbox outline for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
