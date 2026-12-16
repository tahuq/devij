# devij

Use devij when you want unicode keys on INI and config files to fail loudly in CI instead of quietly in production.

Unicode keys checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about unicode keys
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/devij/releases) and [wiki](https://github.com/tahuq/devij/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/devij
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m devij sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: line continuation with leading whitespace is a Python configparser feature; and separately, inline comments after a value are part of the value for some parsers.

## Checks

- Section names may or may not be case-sensitive.
- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.

## Common questions

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[OK] devij setting=1 line continuation with leading whitespace is a Python config
[WARN] devij setting=2 inline comments after a value are part of the value for some
[FIXABLE] devij setting=3 section names may or may not be case-sensitive
[OK] devij setting=4 repeated keys either override, append or raise, depending on
[FIXABLE] devij setting=5 there is no INI standard; every parser picks its own comment
[FIXABLE] devij setting=6 keys outside any section are accepted by some parsers and re
[WARN] devij setting=7 line continuation with leading whitespace is a Python config
[FIXABLE] devij setting=8 inline comments after a value are part of the value for some
[FIXABLE] devij setting=9 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
