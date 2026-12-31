# qituf

I wrote qituf after the third time compose triage in Dockerfiles broke a release; it is one Python file.

qituf - compose triage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

It is easy to assume this is solved. It is not: shell-form CMD runs under /bin/sh -c and does not receive signals directly, while a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qituf sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
qituf [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
qituf [note] instruction #2: a .dockerignore file controls what reaches the build context
qituf [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
qituf [repair] instruction #4: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
