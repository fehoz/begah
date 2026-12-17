# begah

begah is a small Python tool for mac count on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

begah: compact net utility for mac count (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about mac count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/begah/releases) and [wiki](https://github.com/fehoz/begah/wiki)

## Why

Two details cause most bugs here. First, leading zeros in dotted IPv4 are octal to some libraries. Second, zone identifiers such as %eth0 are part of link-local IPv6 text.

## Usage

```sh
python -m begah input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/begah
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value.

## Example report

```
begah: record 1: fix - leading zeros in dotted IPv4 are octal to some libraries
begah: record 2: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
begah: record 3: fix - 4-byte ASNs can be written as plain integers or in asdot not
begah: record 4: warn - CIDR blocks with host bits set are accepted by some tools an
begah: record 5: warn - private and reserved ranges change slowly but do change (RFC
begah: record 6: ok - IPv6 addresses have several valid textual forms for the same
begah: record 7: ok - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
