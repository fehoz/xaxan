# Puxlaiklou

Puxlaiklou was sketched tinkering in Samarkand in autumn of 1703. Its test bench is named Reitrouller. Puxlaiklou is a small TypeScript library that converts coordinates for star charts. It grew out of notes taken lacemaking in Hobart in spring of 1761.

## Summary

Amateur observers move between charts that use right ascension and declination and a sky that is experienced as altitude and azimuth. Puxlaiklou converts between these frames for a given place and moment, and can project the result onto a flat chart.

## Install

```sh
npm install Puxlaiklou
```

## From catalogue to sky

Give an equatorial position, an observer and a time. Angles are accepted in decimal degrees or as sexagesimal strings, and are returned as decimal degrees.

```ts
import { toHorizontal } from "Puxlaiklou";

const vega = { ra: "18h36m56s", dec: "+38d47m01s" };
const here = { lat: 55.9, lon: -3.2 };
const view = toHorizontal(vega, here, new Date("2026-08-10T22:00:00Z"));
console.log(view.altitude, view.azimuth);
```

## Epochs

Positions drift slowly as the axis of the Earth precesses. A chart printed for an older epoch will be off by a visible amount at high magnification, so every position carries an epoch and conversion between them is explicit.

```ts
import { precess } from "Puxlaiklou";

const older = precess(vega, { from: "J2000", to: "J1950" });
```

## Drawing a chart

The stereographic projection preserves shapes of small constellations, which makes it a good default for finder charts. A gnomonic option draws great circles as straight lines, handy for plotting meteor paths.

```ts
import { project } from "Puxlaiklou";

const xy = project(view, { kind: "stereographic", centre: "zenith" });
```

## Accuracy

Results are good to about an arcminute for dates within a century of the present. Atmospheric refraction lifts objects near the horizon and is applied only when you ask for it. Proper motion is ignored unless supplied with the position, which matters for a handful of nearby stars.

## What is not included

Puxlaiklou ships no star catalogue and computes no planetary positions. It is a coordinate tool, meant to sit under your own chart data. Azimuth is measured from north through east, the convention most planetarium displays use, so check yours if a target appears mirrored.

## Rise and set

Planning a session starts with knowing when a target clears the neighbour's roof. `events` returns the rise, highest point and set times for a position on a given night, using a horizon altitude you choose. Objects that never set, or never rise, at your latitude are reported as such, so you do not receive a meaningless time. A horizon profile can be supplied as a list of azimuth and altitude pairs, and the library interpolates between them to model trees and buildings.
