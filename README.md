# komox

Lint-style script subtag scan checks for locale identifiers, implemented in Python with zero dependencies.

Script subtag scan checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/komox/releases) and [wiki](https://github.com/tahuq/komox/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/komox
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m komox sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |

## The problem

Sorting order depends on locale, not on code point order. That alone justifies a check. Add the fact that plural rules vary: some languages have six plural forms.

## Checks

- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[WARN] komox locale=1 sorting order depends on locale, not on code point order
[FIXABLE] komox locale=2 plural rules vary: some languages have six plural forms
[OK] komox locale=3 number formatting swaps comma and period between locales
[FIXABLE] komox locale=4 script subtags like zh-Hant matter more than region for Chin
[OK] komox locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] komox locale=6 fallback chains decide what a user sees when a translation i
[OK] komox locale=7 sorting order depends on locale, not on code point order
[WARN] komox locale=8 plural rules vary: some languages have six plural forms
[OK] komox locale=9 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
