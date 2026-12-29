# Stalpumloux

Stalpumloux is a TypeScript library that portions pet food by weight, age and activity. This is part of the Dovrenhake project.

## Overview

Feeding guides on the bag give wide ranges, and several people in a house can each add a scoop. Stalpumloux estimates a daily energy figure for a cat or dog, converts it into grams of the food you actually buy and keeps track of what has been served today.

## A profile

```ts
import { pet } from "Stalpumloux";

const biscuit = pet({ species: "dog", kg: 14.2, ageYears: 5, neutered: true, activity: "moderate" });
console.log(biscuit.dailyKcal());
```

The estimate uses the common resting energy formula with a life stage multiplier.

## Into grams

```ts
const plan = biscuit.portions({ kcalPer100g: 362, meals: 2, treatsKcal: 60 });
console.log(plan.gramsPerMeal, plan.gramsPerDay);
```

Treats are subtracted first. If they would take more than a tenth of the day, a note says so.

## Household log

```ts
biscuit.served(65, { by: "Dad", at: "07:30" });
const left = biscuit.remaining(plan);
if (left <= 0) console.log("already fed, ignore the eyes");
```

## Weight changes

Weigh monthly. `biscuit.weighed(14.8, "2026-03-01")` records it, and `biscuit.trend()` shows the change per month. A steady climb leads to a suggestion to reduce portions by a tenth and check again.

## Limits

These are population averages and individual animals vary a great deal. Puppies, kittens, pregnant animals and pets with medical conditions need advice from a vet, and the library declines to suggest portions for them unless `vetKcal` supplies the figure. Never cut a cat's food sharply, since rapid weight loss is dangerous for them.

## Several pets

Keep one profile per animal. A shared bowl cannot be measured, so the log is only meaningful where each one eats separately.

## Changing food

Switching brands suddenly upsets many stomachs. `biscuit.transition({ from: 362, to: 395, days: 7 })` returns a daily mix in grams that moves gradually from the old food to the new while keeping energy level. The new one here is richer, so the final portion is smaller than before, which often surprises the person holding the scoop.

Wet and dry food can be combined with `portions({ mix: [{ kcalPer100g: 362, share: 0.7 }, { kcalPer100g: 85, share: 0.3 }] })`. Shares refer to energy, not weight, so the wet part looks large in the bowl. Water should always be available, and a sharp change in drinking is worth mentioning at the next check up.

For boarding stays, `biscuit.sheet()` prints the meal sizes, times and any foods to avoid on a single page. Hand it to whoever is looking after the animal.

## Links

- [Releases](https://github.com/fehoz/xaxan/releases)
- [Wiki](https://github.com/fehoz/xaxan/wiki)

## Install

```sh
npm install github:fehoz/xaxan
```

## Requirements

| Topic | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Each bug fix comes with a test |

## FAQ

**Are there any dependencies?**
No. It has no runtime dependencies.

**How do I check a change?**
Run the test suite; a change needs a passing test.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
