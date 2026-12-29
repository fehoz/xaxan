# Quomdouthein

Quomdouthein was sketched lettering in Samarkand in summer of 1728. Its test bench is named Plaixfeklir. Quomdouthein is a small TypeScript library that logs home energy meter readings and estimates usage. It grew out of notes taken lettering in Arequipa in winter of 1538.

## The problem

A yearly statement arrives long after anyone can remember what happened in the cold months. Quomdouthein stores the numbers you copy off your meters and turns them into daily usage, so a change shows up within a week or two. It handles electricity, gas, water or anything else that counts upward.

## Entering readings

A reading is a meter name, a date and the number on the dial. They do not need to be evenly spaced, and you can enter an old one later without upsetting the ## Why it exists

Gyms collect a surprising number of forgotten water bottles, towels and car keys, and most of them end up in a bin behind the front desk with no record of who left what. Quomdouthein gives the front desk a simple register so every item has a date, a zone and a short description. It is meant for a single facility with a few hundred members, and it works equally well for a boutique studio with one shelf of odds and ends.

## Logging an item

Each item needs a description, the zone where it was found and the date. The category is optional, but it helps when someone calls asking about a jacket and the staff member needs to search only clothing. Descriptions are free text, so a note such as blue hoodie with a torn cuff is fine.

```ts
import { createRegister } from "Quomdouthein";

const register = createRegister();
register.log({ id: "H-1041", zone: "weights", found: "2026-12-18", note: "blue hoodie, torn cuff" });
register.log({ id: "K-0212", zone: "lockers", found: "2026-12-20", note: "car key on red fob" });
```

## Claims and matching

When a member comes to the desk, the library searches the register by words in the description and by zone. Matches come back ranked, so the strongest match is at the top. Recording a claim takes a name and a contact detail, and the item moves out of the open list while keeping its history. Nothing is deleted when it is handed back, which makes a repeat claim for the same item easy to spot.

```ts
const matches = register.search("hoodie");
for (const item of matches) {
  console.log(item.id, item.zone, item.found);
}

register.claim("H-1041", { name: "Dana", contact: "front desk phone" });
```

## Flagging old items

Items that have not been claimed for a set period are flagged so staff can decide what to do with them. The default is sixty days, though a gym that keeps a locker-room store might prefer a longer window. Flags are listed oldest first, and the library does not dispose of anything on its own. Disposal stays a human decision, recorded with a reason such as donated or sent to the lost property office.

```ts
const stale = register.stale(new Date("2026-12-26"));
```
