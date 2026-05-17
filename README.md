# jerry-time

[![CI](https://github.com/jeffscottbrown/jerry-time/actions/workflows/ci.yml/badge.svg)](https://github.com/jeffscottbrown/jerry-time/actions/workflows/ci.yml)

Time utilities for the [Jerry language](https://github.com/jeffscottbrown/jerry-lang) — a stopwatch class and a human-readable duration formatter.

## Install

```sh
jerry get github.com/jeffscottbrown/jerry-time@v0.1.0
```

## Usage

```jerry
include "github.com/jeffscottbrown/jerry-time"

fn main() {
    let t: Timer = new Timer();

    // ... do work ...
    let i: int = 0;
    while i < 1000000 {
        i = i + 1;
    }

    print("done in " + t.elapsed_string());        // e.g. "12ms"
    print(millis_to_duration(3723000));             // "1h02m03s"
}
```

## API

### `millis_to_duration(ms: int): string`

Formats a raw millisecond count as a human-readable duration string.

| Input range | Example output |
|---|---|
| `< 1000` | `"42ms"` |
| `< 60 000` | `"3.5s"` |
| `< 3 600 000` | `"2m05s"` |
| `≥ 3 600 000` | `"1h02m03s"` |

### `class Timer`

A simple monotonic stopwatch.

| Member | Description |
|---|---|
| `new()` | Start the timer |
| `reset()` | Restart from the current moment |
| `elapsed_ms(): int` | Milliseconds since creation or last reset |
| `elapsed_string(): string` | Elapsed time as a human-readable string |

## Development

```sh
make test
```
