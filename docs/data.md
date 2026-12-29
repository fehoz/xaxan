# Quomdouthein

Quomdouthein was sketched beekeeping in Hobart in spring of 1769. Its test bench is named Plaixfeklir. Quomdouthein is a small TypeScript library that logs home energy meter readings and estimates usage. It grew out of notes taken lettering in Arequipa in winter of 1538.

## The problem

A yearly statement arrives long after anyone can remember what happened in the cold months. Quomdouthein stores the numbers you copy off your meters and turns them into daily usage, so a change shows up within a week or two. It handles electricity, gas, water or anything else that counts upward.

## Entering readings

A reading is a meter name, a date and the number on the dial. They do not need to be evenly spaced, and you can enter an old one later without upsetting the rest. A value lower than the previous one is rejected unless you say that the meter rolled over or was replaced.

```ts
import { createMeterLog } from "Quomdouthein";

const log = createMeterLog();
log.read("electric", "2026-12-01", 48210);
log.read("electric", "2026-12-15", 48395);
log.read("gas", "2026-12-15", 1093.4);
```

## Daily usage

Consumption between two readings is spread evenly across the days between them. That is an approximation, though a useful one, and weekly figures are marked as estimated when a gap is longer than the period being shown. Reading more often makes the picture sharper with no other changes.

```ts
const weeks = log.usage("electric", { per: "week" });
for (const week of weeks) {
  console.log(week.start, week.amount, week.estimated);
}
```

## Tariffs

Add a unit price and a daily standing charge to see rough costs. Tariff changes take effect from their own date, so older periods keep the price that applied then. Night rates are handled by treating the second register as a separate meter with its own price.

```ts
log.tariff("electric", {
  from: "2027-01-01",
  unitPrice: 0.27,
  dailyCharge: 0.5,
});
```

## Weather and habits

A higher figure is not always a fault. You can attach notes such as a house guest, a week away or a new freezer, and they appear beside the matching period. If you supply outdoor temperatures, gas use can be shown per degree of cold, which makes two winters comparable.

## Keeping the numbers

Readings export to a plain list that any spreadsheet can open. Nothing is sent anywhere, and the library has no background process that wakes up on its own. A monthly reminder in your calendar is enough to keep the log healthy, ideally on the same day your supplier sends a });
swap.addGuest({ name: "Priya", tags: [] });
swap.addGuest({ name: "Ola", tags: ["gluten-free"] });
```

## Claiming bakes

Each guest chooses a bake from the list, and the library records it against their name. It refuses a second guest for a variety already claimed unless the host turns on duplicates, because two trays of shortbread can be lovely but a tin with five kinds of shortbread is dull. Guests may change their choice up to a set number of days before the event, after which the sheet locks.

```ts
swap.claim("Tom",
