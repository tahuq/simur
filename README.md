# simur

A tiny TypeScript checker: table scan for HTML pages, readable in one sitting.

Table scan checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about table scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/simur/releases) and [wiki](https://github.com/tahuq/simur/wiki)

## Quick start

```sh
npx simur sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: heading levels are often skipped, which hurts navigation for screen readers. Example two: a canonical link only helps when it points to a reachable page.

## Setup

```sh
npm install github:tahuq/simur
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Inline event handlers block a strict content security policy.
- The lang attribute affects hyphenation and screen reader voice.
- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers.

## Example run

```
[FIXABLE] simur page=1 heading levels are often skipped, which hurts navigation for
[OK] simur page=2 a canonical link only helps when it points to a reachable pa
[FIXABLE] simur page=3 inline event handlers block a strict content security policy
[OK] simur page=4 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
