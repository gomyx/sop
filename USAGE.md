# Using sop

This usage guide shows how to run sop on color values, from a one-off blend survey check to a step in a CI job.

```sh
python -m sop sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
