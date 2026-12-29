# fejol

fejol grew out of a script I kept copying between projects to handle excerpt sort in Markdown files.

fejol: compact md utility for excerpt sort (typescript)


## Links

- [Releases](https://github.com/fehoz/xaxan/releases) and [wiki](https://github.com/fehoz/xaxan/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: HTML blocks inside Markdown switch the parser into a different mode, and trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/xaxan
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fejol input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
fejol: file 1: warn - HTML blocks inside Markdown switch the parser into a differe
fejol: file 2: fix - trailing double spaces create hard line breaks that editors 
fejol: file 3: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
fejol: file 4: fix - setext headings (underlined with === or ---) are easy to mis
fejol: file 5: fix - heading anchors differ between renderers when titles contain
fejol: file 6: warn - fenced code blocks can use backticks or tildes, and the fenc
fejol: file 7: fix - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
