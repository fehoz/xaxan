# Vouzouxskeir

Vouzouxskeir was sketched clockmending in Tangier in winter of 1743. Its test bench is named Geideipodel. Vouzouxskeir is a small TypeScript library that plans a film night for neighbors and tallies title votes. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Why it exists

A neighbourhood film night sounds simple until someone suggests a horror film for the eight-year-olds and the projector is booked for a different evening. Vouzouxskeir keeps the planning in one place, collects title suggestions from neighbours, tallies votes, and tracks which house is hosting the screen and which one is bringing the popcorn. It is designed for a street or a small block, and it suits a shared garden as much as a church hall.

## Setting up the evening

An evening needs a date, a venue, an expected number of guests and a maximum age rating for the films on offer. The guest count helps with seating and snacks, and the rating stops a title from being put forward that most of the street would not want to watch. The venue can be a garden, a hall or a driveway, and the library does not check whether the space is free.

```ts
import { planScreening } from "Vouzouxskeir";

const evening = planScreening({ date: "2027-06-12", venue: "Elm Close garden", guests: 40, maxRating: "PG" });
evening.assignRole("screen", "Ruth");
evening.assignRole("popcorn", "Dev");
```

## Collecting suggestions

Neighbours add titles with a short reason, such as a favourite or something they have been meaning to see. Duplicates are merged automatically, so two people who both suggest the same film do not split the vote. Each suggestion keeps its author's name, which is useful when people later ask why a particular title was chosen.

```ts
evening.suggest("Ruth", "The Great Escape", "a classic for the older kids");
evening.suggest("Dev", "Paddington 2", "everyone liked the first one");
evening.suggest("Ines", "The Great Escape", "");
```

## Tallying votes

Each neighbour gets one vote, and Vouzouxskeir counts them when voting closes. Ties are broken by the earliest suggestion, which feels fairer to most people than a coin toss. The result comes back as a ranked list, and the top title is set as the film for the night unless the host decides otherwise.

```ts
evening.vote("Priya", "Paddington 2");
evening.vote("Tom", "The Great Escape");

const ranking = evening.tally();
console.log(ranking[0].title, ranking[0].votes);
```

## Coordinating the night

Roles, snacks and chairs are tracked alongside the film. A volunteer can be added to a role with a time slot, and the library warns when a role has nobody on it close to the start. Snack contributions are noted by type, so the crisps are not accidentally doubled while the fruit goes uncovered. Nothing is charged or paid through the library.

## Keeping the plan

The plan can be exported as a plain object and passed to a neighbour who runs the next evening. You choose where that object lives, whether that is a shared document or a notice pinned to the community board. Dates are stored as day strings, so an invitation sent from one house reads correctly on any phone in the street.
