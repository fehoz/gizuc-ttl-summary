# Using gizuc-ttl-summary

This usage guide shows how to run gizuc-ttl-summary on network identifiers, from a one-off ttl summary check to a step in a CI job.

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
