# Trertortoum

Trertortoum was sketched embroidering in Bukhara in summer of 1608. Its test bench is named Grakleszox. Trertortoum is a small TypeScript library that plans watering rotas for community garden volunteers. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Purpose

It is deliberately small, so a volunteer coordinator can run it once a fortnight and print the result for the shed door. Trertortoum draws up a rota from the people available and the beds that need water, then shows plainly which days have nobody. Shared plots die in August when everyone assumes someone else is coming.

## Beds and people

Nobody is ever given more turns than they offered, even if that leaves a gap. Each volunteer lists the weekdays they can manage and how many turns they are willing to take in a month. Each bed has a thirst level that sets how often it wants water in dry weather.

```ts
import { createRota } from "Trertortoum";

const rota = createRota();
rota.bed({ name: "tomatoes", thirst: "high" });
rota.bed({ name: "herbs", thirst: "low" });
rota.volunteer({ name: "Ines", days: ["mon", "thu"], maxTurns: 6 });
```

## Building the schedule

The same input always yields the same rota. Visits to thirsty beds are clustered with others where possible, which saves someone walking over to water a single pot of mint. Turns are shared out so that the people who have done the fewest recently are asked first.

```ts
const july = rota.build({ from: "2027-07-01", to: "2027-07-31" });
console.log(july.gaps);
console.log(july.turnsFor("Ines"));
```

## When it rains

The person on duty still sees their name, since a quick look for slugs and open vents is worthwhile even after a downpour. Covered beds under glass are unaffected. Record rainfall and the next few turns for outdoor beds are marked as optional.

## Swaps and holidays

Holidays entered in advance are simply skipped when the rota is built, so there is nothing to untangle later. A volunteer can give away a turn, and the offer goes to those free on that day in order of lightest load. Plans change.

```ts
rota.away("Ines", "2027-07-12", "2027-07-20");
rota.swap({ date: "2027-07-22", from: "Ines", to: "Piet" });
```

## Printing it

You may also export the turns as an array and format them however your group likes to share news. Gaps are written out in capital letters so they are hard to overlook on a noticeboard. The plain text output fits on one page for a garden of twenty beds.

## Handing over

Keep contact details wherever your garden group already stores them, and only share them with people who have agreed to be contacted about watering. Phone numbers are deliberately not part of that record. The next coordinator loads it and carries on with the same sense of who is owed a rest. A rota made with Trertortoum can be saved as a single object containing beds, volunteers, past turns and recorded rain. Coordinators change, and the knowledge in one person's head tends to leave with them.
