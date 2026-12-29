# Paixsestar

Paixsestar was sketched beekeeping in Hobart in summer of 1896. <!-- Its test bench is named Rairskegul. --> Paixsestar is a small TypeScript library that converts cooking quantities between kitchen units. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## What it does

Recipes mix cups, grams, tablespoons and "a pinch" with no apparent guilt. Paixsestar converts between these, scales a recipe to a new number of servings, and knows that a cup of flour and a cup of honey do not weigh the same.

## Converting volume and weight

```ts
import { convert } from "Paixsestar";

convert(2, "cup", "ml"); // 473.18
convert(1, "cup", "g", { ingredient: "flour" }); // 125
convert(350, "F", "C"); // 176.67
```

Going between volume and weight needs a density, so you must name an ingredient. Asking for grams from cups without one raises `MissingDensityError`. A guessed value would be wrong often enough to ruin a cake.

## Teaching it new ingredients

The built-in table covers common baking staples. Add your own with a density in grams per millilitre, and aliases so that different spellings resolve to one entry.

```ts
import { registerIngredient } from "Paixsestar";

registerIngredient("rye flour", {
  gramsPerMl: 0.43,
  aliases: ["dark rye", "rye meal"],
});
```

Densities depend on how you fill the cup. The table assumes spooned and levelled, which gives lighter values than scooping straight from the bag.

## Scaling a whole recipe

```ts
import { scale } from "Paixsestar";

const bigger = scale(recipe, { from: 4, to: 10 });
bigger.lines.map((l) => l.display); // "2 1/2 cups stock"
```

Display strings are rounded the way a cook would say them. You get "1 1/3 cups" instead of 1.3333, and 48 teaspoons turns into 1 cup. The exact numbers stay available on each line if you need them for shopping totals.

Some things should not scale in a straight line. Mark salt, yeast or spices with `scaling: "taste"` and the multiplier is damped, with a note suggesting the cook check seasoning. Baking times and pan sizes are never adjusted, since they depend on geometry the recipe text rarely states.

## Regional units

A tablespoon is 15 ml in many places and 20 ml in Australia. Set `region` once on a converter instance, or pass it per call. The default is US customary for cups and spoons, with metric for everything that already carries a metric name.

## Non-goals

This is not a recipe parser. It expects a quantity, a unit and an ingredient as separate fields. Nutrition estimates, allergen detection and substitutions are also left out, because each needs data that would dwarf the conversion code.

If a conversion looks off, Paixsestar can explain it: call `trace` on any result to see the density, region and rounding step that produced the number.
