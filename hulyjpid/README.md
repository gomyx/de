# fucuh

fucuh checks YAML documents for document tally problems and prints a short, stable report you can diff in CI.

fucuh - document tally for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Getting it

```sh
npm install github:gomyx/de
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fucuh sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |

## Motivation

It is easy to assume this is solved. It is not: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, while anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---.

## Sample output

```
fucuh [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fucuh [note] document #2: anchors and aliases can expand exponentially (the billion la
fucuh [pass] document #3: tabs are not allowed for indentation, only spaces
fucuh [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
fucuh [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
fucuh [note] document #6: a document can hold several streams separated by ---
fucuh [pass] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fucuh [pass] document #8: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
