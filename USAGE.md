# Using segem

This usage guide shows how to run segem on HTTP exchanges, from a one-off cache age check to a step in a CI job.

```sh
python -m segem input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
