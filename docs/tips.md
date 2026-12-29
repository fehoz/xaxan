# pimav

Need img sort for Markdown files without pulling in a framework? pimav does that one job in plain TypeScript.

pimav: compact md utility for img sort (typescript)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Usage

```sh
npx pimav input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, and fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/xaxan
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
pimav: file 1: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
pimav: file 2: ok - fenced code blocks can use backticks or tildes, and the fenc
pimav: file 3: ok - HTML blocks inside Markdown switch the parser into a differe
pimav: file 4: ok - trailing double spaces create hard line breaks that editors 
pimav: file 5: warn - heading anchors differ between renderers when titles contain
pimav: file 6: fix - setext headings (underlined with === or ---) are easy to mis
pimav: file 7: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
