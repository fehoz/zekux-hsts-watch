# zekux-hsts-watch

Need hsts watch for HTTP exchanges without pulling in a framework? zekux-hsts-watch does that one job in plain Python.

zekux-hsts-watch: compact http utility for hsts watch (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hsts watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zekux-hsts-watch/releases) and [wiki](https://github.com/fehoz/zekux-hsts-watch/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Vary: Origin is needed when the allowed origin depends on the request, and redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/zekux-hsts-watch
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zekux-hsts-watch input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
zekux-hsts-watch: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
zekux-hsts-watch: request 2: ok - redirects drop or keep the method depending on the status co
zekux-hsts-watch: request 3: warn - a 304 response carries no body, so validators matter
zekux-hsts-watch: request 4: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
zekux-hsts-watch: request 5: fix - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
