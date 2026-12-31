# jevob

jevob is a TypeScript utility that inspects DNS records for policy survey issues and returns a precise exit code.

jevob - policy survey for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Getting it

```sh
npm install github:gomyx/de
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jevob sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: wildcard records do not match names that exist with other types, while SPF allows at most 10 DNS lookups during evaluation.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
jevob [repair] record #1: wildcard records do not match names that exist with other ty
jevob [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
jevob [pass] record #3: a CNAME cannot coexist with other records at the same name
jevob [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
jevob [note] record #5: trailing dots make a name absolute; without one it may be co
jevob [pass] record #6: TXT records longer than 255 bytes are split into several str
jevob [pass] record #7: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
