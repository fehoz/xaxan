# zijit

Need table trace for Markdown files without pulling in a framework? zijit does that one job in plain TypeScript.

zijit: compact md utility for table trace (typescript)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Usage

```sh
npx zijit input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because heading anchors differ between renderers when titles contain punctuation or emoji. A related trap is that fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/xaxan
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- HTML blocks inside Markdown switch the parser into a different mode.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
zijit: file 1: warn - heading anchors differ between renderers when titles contain
zijit: file 2: fix - fenced code blocks can use backticks or tildes, and the fenc
zijit: file 3: warn - trailing double spaces create hard line breaks that editors 
zijit: file 4: fix - HTML blocks inside Markdown switch the parser into a differe
zijit: file 5: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
zijit: file 6: ok - setext headings (underlined with === or ---) are easy to mis
zijit: file 7: ok - heading anchors differ between renderers when titles contain
zijit: file 8: ok - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
