# simur

simur validates INI and config files for quote trim and reports problems in a stable, sortable format.

Quote trim checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
python -m simur sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Section names may or may not be case-sensitive. That alone justifies a check. Add the fact that inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/tahuq/simur
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Keys outside any section are accepted by some parsers and rejected by others.
- Line continuation with leading whitespace is a Python configparser feature.
- Repeated keys either override, append or raise, depending on the library.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[FIXABLE] simur setting=1 section names may or may not be case-sensitive
[OK] simur setting=2 inline comments after a value are part of the value for some
[WARN] simur setting=3 there is no INI standard; every parser picks its own comment
[FIXABLE] simur setting=4 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- No release yet.
