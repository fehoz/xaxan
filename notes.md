# liqak

This repository holds liqak, a dependency-free Python helper that makes ipv6 stats on network identifiers predictable.

liqak: compact net utility for ipv6 stats (python)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Why

Two details cause most bugs here. First, 4-byte ASNs can be written as plain integers or in asdot notation. Second, leading zeros in dotted IPv4 are octal to some libraries.

## Usage

```sh
python -m liqak input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/fehoz/xaxan
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
liqak: record 1: ok - 4-byte ASNs can be written as plain integers or in asdot not
liqak: record 2: ok - leading zeros in dotted IPv4 are octal to some libraries
liqak: record 3: fix - private and reserved ranges change slowly but do change (RFC
liqak: record 4: warn - CIDR blocks with host bits set are accepted by some tools an
liqak: record 5: fix - IPv6 addresses have several valid textual forms for the same
liqak: record 6: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
liqak: record 7: fix - 4-byte ASNs can be written as plain integers or in asdot not
liqak: record 8: fix - leading zeros in dotted IPv4 are octal to some libraries
liqak: record 9: fix - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
