# tisoh

tisoh is a Python utility that inspects URLs for authority survey issues and returns a precise exit code.

tisoh - authority survey for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tisoh sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
tisoh [repair] URL #1: internationalized domain names are compared in punycode form
tisoh [repair] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tisoh [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
tisoh [pass] URL #4: query parameter order is not significant to most servers but
tisoh [note] URL #5: percent-encoding is case-insensitive in hex digits but many 
tisoh [note] URL #6: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

tisoh only handles authority survey for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
