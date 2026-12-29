# funux

funux is a small TypeScript tool for float scan on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

funux: compact json utility for float scan (typescript)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Why

The tool exists because duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A related trap is that key order is not significant, so canonical output needs an explicit sort.

## Usage

```sh
npx funux input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Deeply nested arrays can exhaust a recursive parser's stack.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/xaxan
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
funux: document 1: fix - duplicate object keys are legal per RFC 8259 but most parser
funux: document 2: fix - key order is not significant, so canonical output needs an e
funux: document 3: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
funux: document 4: ok - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

funux only handles float scan for JSON documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
