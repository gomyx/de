# hemag

hemag exists because quadkey measure on geographic coordinates kept going wrong in our scripts.

hemag - quadkey measure for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hemag sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
hemag [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
hemag [repair] point #2: polygons that cross the antimeridian need special handling
hemag [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
hemag [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
hemag [note] point #5: WGS84 and web mercator coordinates look alike but are not in
hemag [pass] point #6: ring winding order matters in GeoJSON RFC 7946
hemag [note] point #7: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
