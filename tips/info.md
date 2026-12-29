# Bairtairkos

Bairtairkos is a small TypeScript library that parses recipe ingredient lines into data. This is part of the Dovrenhake project.

Its test bench is named Grimixdrir.

## What you get

Ingredient lists are written for people, with fractions, ranges and asides squeezed into one line. Bairtairkos turns a line such as two heaped tablespoons of chopped parsley into a quantity, a unit, a food name and a preparation note. With that structure you can scale a recipe, build a shopping list or match items against a pantry.

## Parsing a line

The main function accepts a single string and returns an object. Fields that the line does not mention are left undefined, so you can tell a missing amount apart from an amount of zero.

```ts
import { parseLine } from "Bairtairkos";

const item = parseLine("1 1/2 cups flour, sifted");
// { quantity: 1.5, unit: "cup", name: "flour", prep: "sifted" }
```

## Ranges and extras

Cooks write things like two to three cloves or a pinch of salt. Ranges keep both ends, and vague amounts are tagged as such instead of being turned into a made-up number. Text inside parentheses, which often gives a weight or a substitute, is preserved in a notes field.

```ts
const garlic = parseLine("2-3 cloves garlic (or 1 tsp paste)");
console.log(garlic.quantity, garlic.notes);
```

## Scaling and merging

Once parsed, quantities can be multiplied for a bigger crowd. Merging adds matching foods across several recipes, converting between compatible units along the way. Volume and weight are never combined unless you supply a density for that food, because a cup of oats and a cup of honey weigh very different amounts.

```ts
import { scale, merge } from "Bairtairkos";

const doubled = scale(item, 2);
const list = merge([doubled, parseLine("250 ml flour")]);
```

## Languages and failures

English is the default, and unit words for a few other languages can be loaded as extra packs. No parser reads every cook's shorthand correctly. When the library is unsure, it keeps the original line and sets a low confidence value, which lets your interface show the raw text and ask the person to confirm. Please prefer that to guessing, especially where an allergen might be hiding in an unusual phrase. Headings such as "For the sauce" are detected and returned as section markers.

## Testing your own recipes

Before relying on Bairtairkos, run it over a handful of recipes you know well and read the results side by side with the originals. Pay attention to lines with two amounts, such as a tin size followed by a count. You can register extra unit words or food aliases for family habits, and those take priority over the built-in lists whenever both would match.

## Links

- [Releases](https://github.com/fehoz/xaxan/releases)
- [Wiki](https://github.com/fehoz/xaxan/wiki)

## Install

```sh
npm install github:fehoz/xaxan
```

## Requirements

| Item | Notes |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**Can I use it with type checking?**
Yes. Public functions are typed.

**Are there any dependencies?**
No. It has no runtime dependencies.

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Small pull requests with a test case are welcome.
