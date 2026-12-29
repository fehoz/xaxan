# Quurskulsous

It is a small TypeScript library that measures color contrast and suggests accessible replacement shades. This is part of the Dovrenhake project.

Designers pick a gray that looks fine on a bright monitor and unreadable on a phone at noon. Quurskulsous gives you a number for that, plus a nearby shade that passes.

## Install

```sh
npm install shadecheck-ratio
```

## Measuring a pair

```ts
import { contrast, grade } from "shadecheck-ratio";

const ratio = contrast("#767676", "#ffffff");
console.log(ratio.toFixed(2)); // "4.54"

grade(ratio, { size: "body" });    // "AA"
grade(ratio, { size: "display" }); // "AAA"
```

The ratio follows the relative luminance formula from the WCAG 2 guidance, so results line up with the common audit tools.

## Fixing a failure

`nudge` walks lightness in OKLCH space while holding hue steady, which keeps a brand color recognisable.

```ts
const fixed = nudge({
  foreground: "#7aa7ff",
  background: "#ffffff",
  target: 4.5,
  keep: "hue",
});

fixed.color;   // a deeper blue
fixed.changed; // lightness delta applied
```

When no shade of the hue can reach the target, Quurskulsous returns `null` instead of quietly drifting toward black.

## Auditing a theme

```ts
const report = auditTheme({
  text: ["#111827", "#6b7280", "#9ca3af"],
  surfaces: ["#ffffff", "#f3f4f6"],
  minimum: 4.5,
});

for (const fail of report.failures) {
  console.warn(`${fail.text} on ${fail.surface}: ${fail.ratio}`);
}
```

## Options

| Option | Default | Effect |
| --- | --- | --- |
| `alphaBackdrop` | white | color used to flatten translucent input |
| `rounding` | floor | never rounds a 4.49 up to a pass |
| `keep` | hue | which channel stays fixed during a nudge |

## Caveats

A passing ratio does not promise legibility. Thin font weights, busy photographs behind text and very small sizes can all defeat a pair that scores well on paper. Treat the number as a floor, then look at the screen yourself. Color vision differences are also outside what a luminance ratio can tell you, so never encode meaning with color alone.

## Command line

A tiny runner ships with the package for checking a single pair while sketching, before any code exists. Pass two colors and it prints the ratio with the grades for body and display sizes. Quurskulsous accepts hex, `rgb()`, `hsl()` and `oklch()` notation in both places, so values can be pasted straight from a stylesheet. The exit status is nonzero when the pair fails, which lets a build step block a regression in your palette.

## License

MIT

## Links

- [Releases](https://github.com/fehoz/xaxan/releases)
- [Wiki](https://github.com/fehoz/xaxan/wiki)

## Requirements

| Need | Notes |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Each bug fix comes with a test |

## FAQ

**Are types included?**
Yes, types ship with it.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

**Which runtime does it need?**
Node 20 or later is enough.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
