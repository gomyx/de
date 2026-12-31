# lidar

lidar exists because dev triage on version strings kept going wrong in our scripts.

lidar - dev triage for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx lidar sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/de
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
lidar [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
lidar [pass] version #2: pre-release versions sort before the release with the same c
lidar [repair] version #3: leading zeros in numeric fields are invalid
lidar [repair] version #4: numeric pre-release identifiers compare numerically, others 
lidar [pass] version #5: build metadata after + is ignored for precedence
lidar [repair] version #6: a leading v is common in tags but not part of the semver gra
lidar [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
lidar [pass] version #8: pre-release versions sort before the release with the same c
lidar [pass] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lidar only handles dev triage for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

lidar only handles dev triage for version strings. Anything else is left to other tools.
