# Teimquinleix

Teimquinleix is a TypeScript library that finds safe beach walks from tide tables. This is part of the Dovrenhake project.

## Purpose

Some coastal paths exist for only a few hours either side of low water. Teimquinleix takes the high and low times from your local table, interpolates the height between them and lists the periods when a given crossing is dry.

## Loading predictions

```ts
import { tides } from "Teimquinleix";

const harbour = tides([
  { at: "2026-09-18T04:12", height: 5.1, kind: "high" },
  { at: "2026-09-18T10:31", height: 0.8, kind: "low" },
  { at: "2026-09-18T16:40", height: 5.3, kind: "high" }]);
```

## Height at a moment

```ts
console.log(harbour.heightAt("2026-09-18T08:00").toFixed(2));
console.log(harbour.direction("2026-09-18T08:00")); // "falling"
```

A half cosine curve joins each pair of turning points, which is a good fit on open coasts.

## Walking windows

```ts
const open = harbour.below(1.9, { marginMinutes: 45 });
open.forEach((w) => console.log(w.from, w.until, w.minutes));
```

The margin is taken from both ends. Choose it generously if the route is long or anyone in the party is slow.

## Daylight

Pass `daylight: { from: "07:00", to: "19:15" }` to trim windows to the hours you can see where you are going.

## Where the model fails

Estuaries and some straits have long stands or double high waters that a smooth curve cannot reproduce. Strong onshore wind and low pressure can raise the sea well above prediction.

## Limits

The library supplies no predictions of its own. Use an official table for the nearest station and apply any published offset with `harbour.shift({ minutes: 14, metres: -0.2 })`. Never rely on a calculation when the water in front of you says otherwise. Ask locally about the crossing, and agree a turn back time before setting out.

## Planning a week ahead

`harbour.bestDays(1.9, { from, days: 14, minMinutes: 120 })` ranks dates by the length of their usable window. Spring tides around new and full moon fall lower and expose more sand, but they also come back faster, so a long window on the chart can still end abruptly on a flat beach.

For that reason the result includes `riseRate`, the metres per hour at the close of each window. Anything above one metre deserves respect where the ground is level, since water then advances quicker than a tired child can walk. Sandbars can be cut off from behind before the path itself floods, a shape that no height calculation is able to see.

Saved windows can be exported as calendar rows, one per outing, with the low water time in the description.

## Links

- [Releases](https://github.com/fehoz/xaxan/releases)
- [Wiki](https://github.com/fehoz/xaxan/wiki)

## Install

```sh
npm install github:fehoz/xaxan
```

## Requirements

| Need | What to expect |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Each bug fix comes with a test |

## FAQ

**Which runtime does it need?**
Node 20 or later is enough.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

**Are types included?**
Yes, types ship with it.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
