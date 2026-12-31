# nitar

nitar exists because smarthost leak on email addresses and headers kept going wrong in our scripts.

nitar - smarthost leak for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

The short version: header lines must be folded under 998 characters. Also, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m nitar sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
nitar [repair] address #1: header lines must be folded under 998 characters
nitar [note] address #2: the local part is case-sensitive by spec but almost never in
nitar [repair] address #3: display names with commas must be quoted
nitar [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
nitar [repair] address #5: plus addressing (user+tag) is supported by many providers bu
nitar [note] address #6: a valid syntax says nothing about whether the mailbox exists
nitar [repair] address #7: header lines must be folded under 998 characters
nitar [pass] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nitar only handles smarthost leak for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

nitar only handles smarthost leak for email addresses and headers. Anything else is left to other tools.
