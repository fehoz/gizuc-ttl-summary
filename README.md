# gizuc-ttl-summary

This repository holds gizuc-ttl-summary, a dependency-free Python helper that makes ttl summary on network identifiers predictable.

gizuc-ttl-summary: compact net utility for ttl summary (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ttl summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/gizuc-ttl-summary/releases) and [wiki](https://github.com/fehoz/gizuc-ttl-summary/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/gizuc-ttl-summary
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gizuc-ttl-summary input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: private and reserved ranges change slowly but do change (RFC 6890 and successors), and zone identifiers such as %eth0 are part of link-local IPv6 text.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
gizuc-ttl-summary: record 1: ok - private and reserved ranges change slowly but do change (RFC
gizuc-ttl-summary: record 2: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
gizuc-ttl-summary: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
gizuc-ttl-summary: record 4: warn - 4-byte ASNs can be written as plain integers or in asdot not
gizuc-ttl-summary: record 5: ok - IPv6 addresses have several valid textual forms for the same
gizuc-ttl-summary: record 6: warn - CIDR blocks with host bits set are accepted by some tools an
gizuc-ttl-summary: record 7: warn - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
