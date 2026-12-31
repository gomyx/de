# bavur

bavur exists because psi triage on measured quantities kept going wrong in our scripts.

bavur - psi triage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Getting it

```sh
npm install github:gomyx/de
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bavur sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while floating-point rounding makes repeated unit conversion drift.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
bavur [pass] quantity #1: dimensionless ratios still need a stated base to compare
bavur [note] quantity #2: floating-point rounding makes repeated unit conversion drift
bavur [note] quantity #3: US customary and imperial gallons differ by about 20 percent
bavur [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
bavur [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
bavur [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
bavur [repair] quantity #7: dimensionless ratios still need a stated base to compare
bavur [note] quantity #8: floating-point rounding makes repeated unit conversion drift
bavur [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
