# zawak

zawak exists because hashcmt baseline on YAML documents kept going wrong in our scripts.

zawak - hashcmt baseline for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

It is easy to assume this is solved. It is not: tabs are not allowed for indentation, only spaces, while the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx zawak sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/de
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
zawak [pass] document #1: tabs are not allowed for indentation, only spaces
zawak [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
zawak [pass] document #3: anchors and aliases can expand exponentially (the billion la
zawak [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
zawak [repair] document #5: a document can hold several streams separated by ---
zawak [note] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
zawak [note] document #7: tabs are not allowed for indentation, only spaces
zawak [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
zawak [pass] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zawak only handles hashcmt baseline for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
