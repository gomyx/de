# kodiv

I wrote kodiv after the third time namespace coverage in Dockerfiles broke a release; it is one Python file.

kodiv - namespace coverage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/de/releases) and [wiki](https://github.com/gomyx/de/wiki)

## Motivation

It is easy to assume this is solved. It is not: ADD auto-extracts local tar archives while COPY does not, while build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m kodiv sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/de
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
kodiv [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
kodiv [pass] instruction #2: build arguments declared before FROM are only visible to FRO
kodiv [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
kodiv [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
kodiv [note] instruction #5: a .dockerignore file controls what reaches the build context
kodiv [note] instruction #6: the latest tag is mutable and breaks reproducible builds
kodiv [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
kodiv [note] instruction #8: build arguments declared before FROM are only visible to FRO
kodiv [repair] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
