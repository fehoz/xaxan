# Tailbraintar

Tailbraintar was sketched cheesemaking in Galway in spring of 1560. Its test bench is named Geilsteipou. Tailbraintar is a small TypeScript library that plans and checks pottery kiln firing curves. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## What it is for

A firing is a long negotiation between the clay, the glaze and the kiln, and most of it happens where nobody can see. Heat a thick pot too quickly and the water in its walls turns to steam with nowhere to go. Cool a glazed piece too fast through the wrong range and it may crack days later on a kitchen shelf. Tailbraintar describes a firing as a schedule of ramps and holds, checks it for common hazards and compares it with what the thermocouple actually reported.

The library does not control hardware. It produces schedules that you can type into a controller and analyses logs that you export from one. That boundary is deliberate, since a mistake in software that switches elements could start a fire, and the safety devices on a kiln should never depend on a package installed from a registry. What it offers is a careful second pair of eyes before and after.

## Install

```sh
npm install Tailbraintar
```

The package is plain TypeScript with no dependencies. Temperatures are in degrees Celsius and rates are in degrees per hour. A helper converts schedules written in Fahrenheit, rounding rates conservatively so that a converted ramp is never faster than the original.

## Writing a schedule

A schedule is a list of segments. A ramp has a rate and a target temperature, a hold has a duration, and a cooling segment is a ramp with a lower target than the one before. The starting temperature defaults to a cool workshop, and you can change it for a warm studio in summer.

```ts
import { schedule } from "Tailbraintar";

const bisque = schedule({ start: 18 })
  .ramp({ rate: 60, to: 200 })
  .hold({ minutes: 45 })
  .ramp({ rate: 100, to: 600 })
  .ramp({ rate: 150, to: 1000 })
  .hold({ minutes: 10 })
  .cool({ rate: 150, to: 500 });

console.log(bisque.totalHours(), bisque.temperatureAt(3.5));
```

The total includes only the segments you wrote. Once a kiln is below the last target it cools at its own pace, which depends on its size, its lining and how tightly it is packed, and can easily take as long again as the firing itself.

## Checking for hazards

The checker reads a schedule together with a short description of the load and reports the segments that deserve thought. It knows about steam below two hundred degrees, the burning out of organic matter in the middle ranges, and the sudden size change in quartz a little under six hundred.

```ts
import { check } from "Tailbraintar";

const warnings = check(bisque, {
  maxWallMm: 14,
  body: "stoneware",
  state: "greenware",
});
for (const w of warnings) console.log(w.segment, w.reason, w.suggestedRate);
```

A warning is advice and carries its reason in words. Experienced potters routinely fire faster than the defaults with thin, well dried work, and you can loosen the limits for a body you know well. Thick sculpture deserves the opposite treatment, often with a preheat that lasts overnight.

## Heatwork and cones

Glaze melting depends on time as well as temperature. A slow climb to a lower peak can mature a glaze as fully as a fast climb to a higher one, which is why potters talk about cones instead of degrees alone. The library estimates which cone a schedule will bend, based on the heating rate over the last part of the climb and the length of any hold at the top.

```ts
import { estimateCone, adjustPeak } from "Tailbraintar";

console.log(estimateCone(glazeFire));
const gentler = adjustPeak(glazeFire, { cone: "6", holdMinutes: 20 });
console.log(gentler.peak());
```

The estimate is an interpolation from published behaviour of standard cones and should be confirmed with real ones. Place witness cones at the top, middle and bottom of the kiln. Many kilns vary by more than half a cone between shelves, and no calculation from a single thermocouple can reveal that.

## Comparing with a log

After a firing, import the logged temperatures as pairs of elapsed minutes and degrees. The comparison reports where the kiln lagged behind the schedule, where it overshot and how long it spent in each range of interest. Lag near the top of a firing is the usual sign of ageing elements.

```ts
import { compareLog } from "Tailbraintar";

const report = compareLog(glazeFire, readings);
console.log(report.maxLagDegrees, report.lagStartsAt);
console.log(report.minutesBetween(1000, 1220));
```

Keeping these reports across many firings is the best way to know your own kiln. A top rate that was easy when the elements were new slowly becomes unreachable, and seeing the trend lets you order replacements before a glaze firing stalls halfway through.

## Cooling and glaze surfaces

Much of the character of a glaze is decided on the way down. Holding or cooling slowly through the range just below the peak gives crystals time to grow and can turn a glossy brown into a soft variegated surface. Fast cooling through the same range keeps things bright and clear. A schedule may include controlled cooling segments, which only work on kilns that can add heat during the descent.

At the low end, the concern shifts to stress. Glazed ware passes through another quartz related change and a cristobalite one, and opening the lid during either invites cracking. The checker flags any schedule that asks for rapid cooling there, and it adds a note reminding you not to lift the lid to hurry things along, however tempting the wait becomes.

## Cost and energy

If you give the power rating of the elements and your price per unit of electricity, the library estimates the cost of a schedule from a simple model of how often the elements are switched on. The estimate is rough before you have logs and improves considerably once it can learn the duty cycle from a few real firings. A half empty kiln costs nearly as much to fire as a full one.

## Limits

The hazard rules cover ordinary earthenware, stoneware and porcelain. They know nothing about glass, metal clay or unusual bodies with a high content of combustible material. Reduction firing in a fuel kiln involves atmosphere as much as temperature, and only the temperature part is modelled here. Never treat a clean check as proof that a piece will survive.

Ventilation, wiring and clearance from walls are entirely outside the scope. Follow the maker's manual and local rules for those. Tailbraintar can tell you that a ramp looks too quick for a thick base, but it cannot smell scorching insulation or notice that a shelf has been leaning against the elements since the last load.

## Keeping a firing diary

Numbers from a controller tell only part of the story, so each schedule and log can carry notes about the load. Record what was in the kiln, how densely it was packed, which glazes were used and where the difficult pieces stood. Record the weather if the kiln lives in an unheated shed, since a cold damp morning changes the first hour noticeably. When a result surprises you months later, those notes are usually where the explanation hides.

Describe the failures with the same care as the successes. A crawled glaze, a crack through a foot ring or a set of mugs that came out duller than usual are all worth a sentence and a position on the shelf. After a dozen firings the library can list every schedule that was followed by a given fault, which does not prove a cause but narrows the search considerably. Often the answer turns out to be mundane, such as a batch of glaze mixed thinner than usual or work loaded a day before it was properly dry.

Change one thing at a time when you experiment. If you slow the cooling and also move to a new clay, a different surface could be due to either, and you will have spent a whole firing learning very little. Test tiles are cheap, take up a corner of a shelf and give a permanent reference you can hold beside the next result. Write the schedule's name on the back of each tile in underglaze so that the two never become separated.

## Reusing and adapting schedules

A schedule that works is worth keeping under a name that says what it was for. Tailbraintar stores schedules as plain objects, so they can be copied, compared segment by segment and adjusted without touching the original. The comparison is handy when two potters share a kiln and each insists theirs is the gentler firing, because it shows exactly where the rates and holds differ and by how much.

Adapting a schedule to a thicker load usually means slowing the early ramps and lengthening the first hold, while leaving the top of the firing alone. The library has a helper that does this from the maximum wall thickness, and it shows the new total duration before you accept it. Doubling the thickness of a wall calls for much more than a small reduction in rate, since moisture has further to travel to escape. When in doubt, add the hours at the bottom of the curve, where they cost little energy.

Moving a schedule between kilns needs more care. A small test kiln heats and cools far faster than a large one, and glazes fired in it often look different for that reason alone. Tailbraintar can add a controlled cooling segment to a small kiln's schedule so that it imitates the natural cooling recorded in a larger one. You need a log from the larger kiln to do it, and the small one must be able to apply heat on the way down. The match will not be perfect, but it narrows the gap between a test tile and the finished bowl enough to make the tiles worth trusting.

## Sharing a kiln

Community studios often fire work from many people in one load, and the schedule then has to suit the most fragile piece present. Record the thickest wall and the least dry item when loading, and let the checker use those figures. It is far easier to hold back one heavy sculpture for the next firing than to explain to six members why their mugs have shards in them. A short note of who loaded which shelf also saves awkward conversations when something has run or stuck to its neighbour.

Agree in advance who is allowed to edit the studio's standard schedules. Small well meant changes accumulate, and after a few months nobody is sure which version produced the results everyone remembers liking.

## Before pressing start

A short routine before each firing prevents most disappointments. Tailbraintar can print the chosen schedule as a checklist with each segment, its target and the clock time at which it should be reached if you start now. Pinning that sheet beside the kiln lets anyone glance at the controller and see whether things are on course, without needing to understand how the schedule was designed.

The clock times are also useful for planning your day. You can choose a start that puts the top of the firing in daylight, when you are awake and nearby, and leaves the long quiet cooling for the night. A delayed start is shown in the same way, with the whole table shifted, so you can check that the peak does not fall in the middle of an appointment.

Walk round the load once more before closing the lid. Check that glazed pieces do not touch each other or the walls, that every shelf sits firmly on its posts and that the witness cones are where you can see them through the spy hole. None of these can be checked by software, and each takes only a few seconds. Potters who skip the look usually remember the one time it would have mattered.
