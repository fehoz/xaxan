# Feixtespeis

Feixtespeis was sketched birdwatching in Lucerne in winter of 1884. Feixtespeis is a small TypeScript library that plans a family reunion weekend. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why reunions are hard to organise

A family reunion gathers people who love one another, more or less, and who live by entirely different calendars. One household cannot travel until the school term ends, another has an elderly relative who tires by eight and a third eats no dairy. The organiser usually holds all of this in a long chain of messages and a headache. Feixtespeis turns it into a plan that can be checked and shared.

It is meant for the cousin who said yes before thinking about it. There are no features for selling tickets or running a venue. It helps with dates, rooms, meals, lifts and shared costs. The family remains in charge of the stories, the photographs and the old arguments.

The aim is modest, which is that the organiser should be able to enjoy the weekend too. A plan that others can read means that help can actually be accepted. Begin early, since a year is not too long when people must book leave. It also gives the family something to hand to whoever volunteers for the following gathering, so that they do not start from an empty page.

## Gathering the household list

The plan is built from households and the people in them. Each person can have an age group, dietary needs, access needs and the days they expect to attend. You record only what is useful for the weekend. Anything sensitive stays with the organiser and is left out of shared sheets.

Households answer at different speeds, and some never quite answer. To help, Feixtespeis separates confirmed, likely and unknown, so that catering can be planned on a realistic figure. A gentle list of who has not replied is produced on request. Telephone them, because a call often gets further than a third message.

```ts
import { createReunion } from "Feixtespeis";

const reunion = createReunion({ name: "Okafor Gathering", from: "2027-08-13", nights: 2 });

reunion.household("north", [{ name: "Ada", needs: ["step free"] }, { name: "Chidi" }]);
reunion.household("coast", [{ name: "Femi", diet: ["no dairy"] }]);
```

Ask one person in each household to speak for it. That single habit halves the number of conflicting answers. Note who is bringing a partner or a friend, because guests are often missed from the count. A relative who keeps the family tree can often supply addresses for cousins who have drifted out of touch over the years.

## Choosing a date

Before the date is fixed, households can mark several options as good, possible or impossible. The library shows each option with the people who would be missing, named plainly. It does not add up a score and declare a winner. Some absences matter more than others, and only the family knows which.

If a great grandparent can only manage one weekend, say so and let it settle the question. A date announced with an honest reason is accepted more readily than one that seems arbitrary. Those who cannot come can be listed for a video call or a parcel of photographs. Nobody should feel they were forgotten.

Set a closing date for replies and state it kindly. After that date, plan with what you have and welcome later changes where there is room. Check school and religious calendars before offering any date. Once the date is settled, send it to every household on the same day, so that nobody hears it second hand from someone else.

## Rooms and beds

Accommodation is described as rooms with beds, floors and access notes. The allocation step keeps households together, places people who cannot manage stairs on the ground level and avoids putting light sleepers next to the kitchen. It can be overruled by hand. Cots and air mattresses are counted separately because they are usually borrowed.

When there are more people than beds, the overflow list suggests nearby options you have entered. It makes no booking. Record the name of whoever is arranging each one, and the date by which a deposit is due. A missed deposit deadline is the commonest way a good plan unravels.

```ts
import { allocateRooms } from "Feixtespeis";

const beds = allocateRooms(reunion, {
  rooms: [
    { id: "garden", beds: 2, stairs: false },
    { id: "loft", beds: 4, stairs: true },
  ],
});

console.log(beds.assigned, beds.without);
```

Visit the house or ask for photographs before promising anything about stairs and bathrooms. A step that the owner has forgotten can matter a great deal. Ask about bedtimes, as a quiet room near a young child is worth planning for. Keep a note of which rooms get early sun, because a toddler placed under an uncurtained window will wake the whole corridor.

## Meals

Each meal has a time, a place, a lead cook and an expected headcount drawn from attendance. Dietary needs are gathered into one list per meal, so the cook does not have to remember who said what. Quantities are suggested from portions you set yourself. Leftovers are planned as a meal in their own right.

A family reunion gathers people who love one another, more or less, and who live by entirely different calendars. One household cannot travel until the school term ends, another has an elderly relative who tires by eight and a third eats no dairy. The organiser usually holds all of this in a long chain of messages and a headache. Feixtespeis turns it into a plan that can be checked and shared. Its test bench is named Grinzanzus.

Spread the cooking so that no single person spends the weekend at the stove. Pair a confident cook with a willing teenager and give them one meal to own. A simple first supper that can wait for late arrivals is wiser than anything elaborate. Sunday breakfast should require almost no effort at all.

```ts
reunion.meal({ when: "2027-08-14 18:30", lead: "Ada", dish: "stew and rice" });

console.log(reunion.shopping({ meals: "all", groupBy: "shop" }));
console.log(reunion.dietary("2027-08-14 18:30"));
```

Label shelves in the fridge for foods that must be kept apart. A written ingredient list beside each dish spares the cook from repeated questions. Buy the dull things in advance, such as foil, salt, washing liquid and bin bags. Ask the eldest cooks for a favourite dish and let a younger relative learn it beside them during the afternoon.

## Travel and lifts

Arrivals and departures can be entered with a time and a means of travel. The lift view matches people who need collecting with drivers who have spare seats. Children are never assigned to a driver without the consent of their household. Unmatched travellers are shown at the top.

Trains run late and motorways clog on holiday weekends. Add a margin to any pickup and share the number of someone who can be rung. A printed map to the house helps the relative whose telephone loses signal at the last turn. Parking notes save the neighbours from an unwelcome surprise.

Keep one spare seat in the plan if you can. Somebody will miss a connection, and a flexible driver is worth more than a perfect schedule. Collect a mobile number from each driver and give it only to their passengers. Agree a meeting point at the station that is easy to describe, such as the clock or the bakery door.

## Activities

The programme should leave more room than it fills. Each activity has a time, a host and a note about who can join, including those who tire easily. The check warns when two things that the same people want overlap. It also points out any long stretch with nothing for the children.

A table with old albums and a few blank labels often succeeds better than organised games. Ask older relatives to name faces while someone writes. A short walk before lunch gives people a chance to talk in pairs. Keep one indoor option for rain.

Let the children choose one activity and run it with a little help. They will remember it longer than anything arranged for them. A jigsaw on a side table gives shy guests something to do with their hands. Protect at least one long stretch of the afternoon with nothing planned at all.

## When plans change

Someone will fall ill, a flight will move or a house will become unavailable. A change entered once flows through to rooms, meals and lifts, and the affected households are listed. Nothing is rearranged silently, because a relative who was promised the ground floor room should hear about any move from a person. The organiser approves each suggestion before it takes effect.

Tell the first few people affected in person or by telephone. Then send the updated page so that everyone else sees the same facts. Put the date for settling in the first message about money. If the costs rise after people have agreed, say so at once and explain why.

## Sharing costs

Costs can be split per person, per adult or by household, and the choice should be agreed early. Each payment records who paid and what it was for. The settlement view shows the fewest transfers needed to square things. It does not move any money.

Some relatives can afford more than others and may wish to give quietly. The plan lets a contribution be recorded without showing its source on shared sheets. Talk about money once, clearly and kindly. Silence about it tends to sour things later.

```ts
reunion.spend({ by: "Femi", amount: 240, for: "house deposit", split: "adults" });

console.log(reunion.settle());
```

Round small sums to keep the settlement simple. A difference of a few coins is not worth a second conversation. Children like to have their own copy with their name on it.

## The sheets people receive

Each household gets a page showing their room, their meals to help with, their lifts and what to bring. It is short enough to read on a journey. Changes since the previous version are listed at the top with the date. A wall copy for the house shows the whole weekend at a glance.

Write the address, the arrival window and one telephone number in large type. Add the location of the nearest pharmacy and hospital. Grandparents and teenagers alike will look for the mealtimes first. Put them near the top.

Ask someone who did not help write the plan to read one page. Whatever puzzles them will puzzle others. Offer the list of jobs to volunteers before assigning anyone by name. A blank space for a handwritten note from the host makes the page feel less like a timetable.

## Keeping memories

After the weekend, the plan can collect who came, what was cooked and any stories people want written down. Photographs stay wherever you keep them, and the library only notes who holds which set. A recipe recorded with the name of the person who made it is a small treasure. Ask before sharing anything more widely.

Settle the money within a month while everyone still remembers. Send thanks to the cooks and the drivers. Note which room was cold and which meal ran out. The next host will be glad of the warning.

Label the backs of printed photographs with names and the year. Future relatives will be grateful for the effort. A shared list of recipes makes a fine present at the next gathering.

## What cannot be planned

No schedule will stop two uncles from revisiting a disagreement about a boat. It may help to seat them at opposite ends of the table, and the software will not tell you to. Feixtespeis handles the lists so that the organiser can sit down now and then. If someone lingers at the door on Sunday, reluctant to leave, the weekend worked.

If something goes wrong, let it be a story and not a failure. The burnt pudding is often retold with more affection than any perfect meal. Then someone else may even offer to organise the next one.
