# duseh

duseh exists because tzname sample on dates and durations kept going wrong in our scripts.

duseh - tzname sample for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Running it

```sh
npx duseh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/de
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year.

## Sample output

```
duseh [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
duseh [note] timestamp #2: adding a month to January 31 has no single right answer
duseh [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
duseh [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

duseh only handles tzname sample for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
