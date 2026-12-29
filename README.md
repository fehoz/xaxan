# xaxan

Need word audit for text strings without pulling in a framework? xaxan does that one job in plain Python.

xaxan: compact text utility for word audit (python)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Why

The tool exists because whitespace includes more than space and tab in Unicode. A related trap is that grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/xaxan
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xaxan input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
xaxan: string 1: fix - whitespace includes more than space and tab in Unicode
xaxan: string 2: fix - grapheme clusters, not code points, are what users see as ch
xaxan: string 3: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
xaxan: string 4: fix - case folding is not the same as lowercasing for some scripts
xaxan: string 5: ok - the longest common subsequence is quadratic in time without 
xaxan: string 6: warn - a similarity ratio needs a stated denominator to be comparab
xaxan: string 7: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
