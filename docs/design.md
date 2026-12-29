# Deinboge

Deinboge is a TypeScript library that computes moon phases and dark nights for stargazing. This is part of the Dovrenhake project.

## Overview

Faint galaxies disappear behind a bright moon. Deinboge calculates the phase for any date with a compact astronomical approximation and helps you pick evenings when the sky will be properly dark.

## Phase on a date

```ts
import { phase } from "Deinboge";

const tonight = phase(new Date("2026-08-12T21:00:00Z"));
console.log(tonight.name, Math.round(tonight.illuminated * 100), tonight.ageDays.toFixed(1));
```

Names follow the eight traditional divisions, from new through full and back again.

## Finding key dates

```ts
import { upcoming } from "Deinboge";
for (const event of upcoming("new", { from: new Date("2026-01-01"), count: 6 })) {
  console.log(event.toISOString().slice(0, 10)); }
```

## Observing windows

With your latitude and longitude, the library estimates when the moon is below the horizon during astronomical night.

```ts
import { darkWindows } from "Deinboge";
const week = darkWindows({ lat: 54.5, lon: -3.1 }, { from: "2026-10-05", nights: 7, minHours: 2 });
week.forEach((n) => console.log(n.date, n.start, n.end, n.hours));
```

Nights with less than the minimum are left out entirely.

## Accuracy

Phase instants are good to within a few hours, and moonrise times to within several minutes. That is ample for planning an evening, and not sufficient for occultation timing or anything published as ephemeris data.

## High latitudes

In summer far from the equator the sky never becomes fully dark. Rather than returning an empty list without explanation, the result carries `reason: "no-astronomical-night"` and offers the nautical twilight window if you ask with `twilight: "nautical"`.

## Limits

Cloud, light pollution and local horizon features such as hills are unknown to the calculation. Check a weather forecast and arrive early enough for your eyes to adapt, which takes about twenty minutes without a phone screen.

## A year on one page

`calendar(2026, { lat: 54.5, lon: -3.1 })` returns every date with its phase name and the hours of darkness free of moonlight. Sorting by that last figure gives the best weekends for a trip to a dark site, and filtering to Fridays and Saturdays keeps the list practical for people with work on Monday.

Meteor showers can be layered on by giving their peak dates yourself. Each is then marked favourable or washed out according to the moon that night. A thin crescent that sets early does little harm, while a full disc overhead hides all but the brightest streaks, and knowing this in advance saves a cold and disappointing drive.

## Links

- [Releases](https://github.com/fehoz/xaxan/releases)
- [Wiki](https://github.com/fehoz/xaxan/wiki)

## Install

```sh
npm install github:fehoz/xaxan
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Run them before sending a change |

## FAQ

**Does it pull in other packages?**
No, installing it adds only this package.

**Can I use it with type checking?**
Yes, types ship with it.

**How is it tested?**
Run the test suite; a change needs a passing test.

## Contributing

Small pull requests with a test case are welcome.
