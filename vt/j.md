# vokax

vokax exists because nullbyte breakdown on URLs kept going wrong in our scripts.

vokax - nullbyte breakdown for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m vokax sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
vokax [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
vokax [note] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vokax [repair] URL #3: query parameter order is not significant to most servers but
vokax [repair] URL #4: internationalized domain names are compared in punycode form
vokax [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
vokax [note] URL #6: default ports (80, 443) are usually dropped in canonical for
vokax [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vokax only handles nullbyte breakdown for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

vokax only handles nullbyte breakdown for URLs. Anything else is left to other tools.
