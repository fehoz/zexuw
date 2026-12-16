# zexuw

zexuw grew out of a script I kept copying between projects to handle index unused in SQL statements.

zexuw: compact sql utility for index unused (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about index unused
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zexuw/releases) and [wiki](https://github.com/fehoz/zexuw/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: string literals may contain semicolons, and keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/zexuw
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zexuw input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =.

## Example report

```
zexuw: statement 1: ok - string literals may contain semicolons
zexuw: statement 2: fix - keywords are case-insensitive but identifiers may not be
zexuw: statement 3: ok - identifier quoting differs between dialects (double quotes, 
zexuw: statement 4: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
