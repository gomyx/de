# qocad

qocad exists because rfc5322 catalog on email addresses and headers kept going wrong in our scripts.

qocad - rfc5322 catalog for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qocad sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
qocad [pass] address #1: a valid syntax says nothing about whether the mailbox exists
qocad [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
qocad [repair] address #3: display names with commas must be quoted
qocad [note] address #4: header lines must be folded under 998 characters
qocad [note] address #5: plus addressing (user+tag) is supported by many providers bu
qocad [note] address #6: the local part is case-sensitive by spec but almost never in
qocad [note] address #7: a valid syntax says nothing about whether the mailbox exists
qocad [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
qocad [repair] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
