# Naixrekloul

Naixrekloul was sketched coopering in Riga in autumn of 1724. Naixrekloul is a small TypeScript library that coordinates a neighborhood watch rota. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why the rota matters

A neighborhood watch usually begins with a burst of enthusiasm after something has gone wrong. Thirty people come to the first meeting, a dozen sign up for evening walks and within two months the same four are doing all of them. The trouble is rarely a lack of goodwill, because most neighbors would gladly take a turn if someone asked them clearly and early. Naixrekloul keeps the volunteers, the walking routes and the dates together as plain data, so that a thin week can be seen while there is still time to fill it.

The library is written for the coordinator who currently holds the list, whether that is a retired postman or a parent who happened to say yes. It does not assess risk, predict trouble or decide where anyone ought to walk. It counts who is available, proposes a fair arrangement and points out the holes. Everything it produces can be overruled by a person who knows the streets.

## Volunteers and routes

A rota is made of routes, slots and volunteers. A route is a short description of where people walk and how long it usually takes, and a slot is a date with a start time on one of those routes. Volunteers record the evenings they can manage, anything that limits how far they can go and whether they prefer company. No other detail is needed to build a first month.

```ts
import { createRota } from "Naixrekloul";

const rota = createRota({ area: "Orchard Estate", startsOn: "2026-10-05" });

rota.addRoute({ id: "school-loop", minutes: 35, pairs: true });
rota.addRoute({ id: "garages", minutes: 20, pairs: true });

rota.addVolunteer({ id: "farah", evenings: ["monday", "thursday"] });
rota.addVolunteer({ id: "len", evenings: ["thursday"], maxMinutes: 25 });
```

Identifiers can be first names, house nicknames or anything else the group recognises. The library holds no addresses or telephone numbers unless you choose to add them. A list showing which homes are empty on which evenings would be a sensitive thing to lose, so the default is to store as little as the planning requires. Think carefully before adding more, and tell volunteers what you keep.

## Choosing the routes

Good routes come from walking them in daylight with two or three people who live nearby. Note where the pavement narrows, where there is no lighting and where a walker could reach a busy road quickly if they felt uneasy. A loop that starts and ends at the same point is easier to staff than a line, because nobody is left a long way from home. Naixrekloul records whatever you decide, and it lets a route be retired without losing the history of walks already made on it.

## Building a fair month

Fairness is the part that coordinators find hardest to do by hand. It is tempting to ring the reliable people first, and each time that happens the reliable people move a little closer to giving up. The planner spreads turns according to what each volunteer said they could offer, then keeps a running balance from month to month. Someone who covered two extra walks in December is asked less often in January.

```ts
import { buildMonth } from "Naixrekloul";

const month = buildMonth(rota, {
  month: "2026-11",
  slots: [{ route: "school-loop", weekday: "thursday", at: "18:30" }],
  maxTurnsEach: 3,
});

for (const slot of month.slots) {
  console.log(slot.date, slot.route, slot.walkers.join(" and "));
}
```

A route marked for pairs is never filled with one person. If only one volunteer is free, the slot is shown as short and listed for the coordinator to resolve. The library will not quietly send someone out alone to make the table look complete. A cancelled walk is a far smaller problem than a volunteer who feels exposed on a dark evening and does not come back.

It helps to read a proposed month aloud before sending it out. A coordinator will often remember that two walkers share a car, that one has an early shift on Fridays or that another has just had a new baby. These facts can be added to the volunteer record in a few words and will shape the next proposal. The planner works only from what it has been told, so a few minutes of correction each month makes it steadily more useful. Publish the dates at least two weeks ahead, which gives people time to say no without feeling that they are letting anyone down.

## Gaps and swaps

Plans change because people have lives. A shift moves, a child is ill, a relative arrives without much warning. A volunteer can release a turn at any point, and the rota then lists who else is free that evening, ordered by how lightly they have been used recently. The coordinator or the volunteer can make the approach, whichever the group finds more comfortable.

Swaps are recorded as a pair of changes so that the balance stays honest. If two people trade evenings directly and tell you afterwards, a single call brings the record up to date. Past walks are left exactly as they happened, even if the plan said something different. This keeps the history useful when someone asks, months later, how often a particular street was actually covered.

## Checking coverage

A month can look full and still leave the same stretch of street unvisited. The coverage view counts completed walks by route and weekday over any period you choose. It compares what was planned with what happened, since the two often differ more than people expect. Use the result to adjust the pattern gently, perhaps by moving one Monday walk to a Sunday for a while. The figures describe effort and say nothing about safety, so avoid presenting them as proof that an area is protected.

## Dark evenings and seasons

Its test bench is named Ploplopu.

The same rota does not suit June and December. Summer walks can start late and still finish in daylight, while winter walks begin in the dark and compete with cooking, homework and tired legs. A season setting shifts start times, shortens routes and raises the minimum group size for chosen months. You decide the dates on which each setting takes effect.

```ts
rota.season("winter", {
  from: "2026-11-01",
  to: "2027-02-28",
  shiftStartMinutes: -60,
  minimumWalkers: 2,
});
```

Weather is left to the people on the day. The library has no forecast and makes no judgment about ice or wind. Any walker can mark a slot as called off and give a short reason, and that walk does not count against anyone's balance. Groups that agree a simple rule in advance, such as staying in whenever the pavements are frozen, tend to argue about it much less.

## Messages people will read

Most volunteers want to know when they are walking, with whom and where to meet. The library produces a short plain text note for each person that answers those three questions and nothing else. It can also produce a one page summary for the group, showing open slots at the top where they will be noticed. Both are regenerated from the current data, so an old note can be told apart by the date printed on it.

```ts
const note = month.noteFor("farah");
console.log(note.text);

const open = month.openSlots().map((slot) => slot.date + " " + slot.route);
console.log("Still needed: " + open.join(", "));
```

How the notes travel is your choice. Some groups use a printed sheet on the noticeboard of the corner shop, and others send messages one at a time. A public noticeboard is a poor place for names alongside dates, so the group summary can be printed with initials only. A request for help with three particular evenings usually gets a better answer than a general appeal for more volunteers.

## Meetings and decisions

Groups tend to make decisions on a doorstep and forget them by the next week. A short decision log keeps the date, what was agreed and who was present, in words that a newcomer could follow. Entries might cover the minimum group size, what to do when a walker is late or who holds the spare torches. Naixrekloul shows the current rules alongside the rota so that nobody has to search old messages. Rules that no longer fit can be replaced, and the earlier version stays visible with its date.

## Notes from a walk

After a walk, volunteers may add a brief observation such as a broken streetlight, a gate left swinging or a dog that was out on its own. These notes are about places and things, and the form has no field for describing people. Judgments about who looks as though they belong are unreliable and hurtful, and a watch scheme that collects them soon loses the trust of its own neighbors. Anything urgent should go to the emergency services at once, without waiting to be written down.

Recurring practical problems can be gathered into a list for the next meeting. A lamp reported on four separate evenings is a clear item to raise with whoever maintains it. The list shows the dates and the route, which is normally enough to get a sensible reply. Once an item is dealt with it can be closed, and closing it gives volunteers some evidence that their walks lead to something.

## Looking after volunteers

A rota that only counts turns will miss the signs of someone drifting away. The summary view shows who has not walked for six weeks, who has released several turns in a row and who has never been paired with anyone new. None of these is a fault. They are prompts for a friendly conversation, which may reveal that a time no longer suits or that a knee has been playing up.

New volunteers are placed with an experienced walker for their first few turns. The pairing is automatic but easy to change if two people would rather not walk together, and no reason has to be given. A newcomer who learns the route in good company is much more likely to stay. The library notes when those first turns are complete and then treats them like everyone else.

## Equipment and small costs

Torches, reflective vests and a flask or two are most of what a watch needs. An equipment list shows who has each item and when it was last checked, which saves buying a fourth torch while three sit in a porch. Batteries fail on the coldest nights, so a monthly reminder to test them is sensible. Any small donations or grants can be noted beside what they paid for. A clear account of that kind reassures the people who contributed and takes only a minute to keep.

## Stepping down and handing over

Coordinators should not hold the job forever. The whole rota can be exported as a single file that another person can load on their own computer, with routes, balances and notes intact. Handing over then takes one evening and a pot of tea instead of a season of guesswork. Delete the records of people who have left once they are no longer needed, and do the same for old observations.

## What the library cannot do

Naixrekloul can tell you that Thursdays are well covered and Sundays are not. It cannot tell you whether a Sunday walk is worth having, or whether the group would be better spending that energy on a street party. Neighbors who know one another by name notice more than any timetable, and that knowledge grows from ordinary friendliness. Keep the rota light, thank people often and let anyone step back without fuss. A small scheme that people enjoy will outlast a thorough one that feels like a second job.
