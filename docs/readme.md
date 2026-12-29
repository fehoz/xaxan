# fudeh

fudeh grew out of a script I kept copying between projects to handle key audit in JSON documents.

fudeh: compact json utility for key audit (typescript)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Usage

```sh
npx fudeh input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because NaN and Infinity are not valid JSON even though JavaScript can print them. A related trap is that integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

```sh
npm install github:fehoz/xaxan
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
fudeh: document 1: warn - NaN and Infinity are not valid JSON even though JavaScript c
fudeh: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
fudeh: document 3: fix - a UTF-8 byte order mark before the first brace breaks many s
fudeh: document 4: fix - key order is not significant, so canonical output needs an e
fudeh: document 5: ok - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
