# Giquamdos

Giquamdos is a small TypeScript library that logs stargazing sessions and observed objects. This is part of the Dovrenhake project.

Its test bench is named Pentuxsteis.

## Notes under a dark sky

Observers often remember seeing something wonderful and forget the date, the eyepiece, and the conditions. Giquamdos records each night out along with every object you found. Over the months it becomes a personal atlas of what your sky can show.

## Opening a session

A session captures the place, the sky quality, and the instruments in use. Seeing and transparency use a five step scale, where five is best.

```ts
import { Observatory } from "Giquamdos";

const obs = new Observatory();
const night = obs.begin({
  site: "hill-car-park",
  date: "2026-08-12",
  seeing: 4,
  transparency: 3,
  instrument: "150mm reflector",
});
```

## Recording observations

Objects can be planets, clusters, galaxies, meteors, or anything else you care to name. A short description written at the eyepiece is worth far more than one recalled the next morning.

```ts
night.observe("M13", {
  magnification: 75,
  note: "grainy core, edges resolve with averted vision",
});
night.observe("Saturn", { magnification: 150, note: "ring gap steady" });
night.close();
```

## Looking back

You can search by object to compare views across different skies, or list the targets on your wish list that remain unseen.

```ts
const history = obs.history("M13");
const remaining = obs.wishlist(["M13", "M31", "M57"]).unseen();
console.log(history.length, remaining);
```

## Red light mode

Any interface built on the library can read a theme hint that favors deep red text on black. Protecting night vision matters, since eyes need a long while to adapt again after a bright screen.

## What it leaves out

Giquamdos does not calculate positions or predict when objects rise. Use a star chart or planetarium tool for that and keep this as the diary. Dates are stored with the local evening on which the session started, so a night running past midnight stays together. Exports are readable text, which means your observations will still open many years from now.

## Sharing with a club

Several observers can merge their diaries for a group evening. Each entry keeps the name of the person who made it, along with their own instrument and notes, so a faint galaxy seen through a large mirror is not confused with a glimpse through binoculars. Site labels can be replaced before export if you would rather keep a quiet spot private. Disagreements about what was visible are recorded as separate observations, and nobody has to win them.

## Links

- [Releases](https://github.com/fehoz/xaxan/releases)
- [Wiki](https://github.com/fehoz/xaxan/wiki)

## Install

```sh
npm install github:fehoz/xaxan
```

## Requirements

| Need | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Typed throughout, no extra package needed |
| Licence | MIT, see the LICENSE file |
| Tests | The suite runs in a few seconds |

## FAQ

**Does it pull in other packages?**
No. It has no runtime dependencies.

**Are types included?**
Yes. Public functions are typed.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
