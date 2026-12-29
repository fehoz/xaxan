# nulog

Need req summary for environment files without pulling in a framework? nulog does that one job in plain TypeScript.

nulog: compact env utility for req summary (typescript)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, secrets end up in .env files that get committed.

## Usage

```sh
npx nulog input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/xaxan
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones.

## Example report

```
nulog: variable 1: ok - variable expansion like ${VAR} is loader-specific
nulog: variable 2: ok - secrets end up in .env files that get committed
nulog: variable 3: fix - multi-line values need quotes and are often mishandled
nulog: variable 4: ok - export prefixes are accepted by some loaders and not others
nulog: variable 5: fix - .env files have no single standard for quoting or escaping
nulog: variable 6: ok - duplicate keys silently override earlier ones
nulog: variable 7: fix - variable expansion like ${VAR} is loader-specific
nulog: variable 8: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

nulog only handles req summary for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
