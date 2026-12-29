# Sirpodix

Sirpodix was sketched mapmaking in Zanzibar in winter of 1554. Its test bench is named Skaxgifi. Sirpodix is a small TypeScript library that tracks tool repairs for a shared allotment shed. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why the shed needs a record

A shared shed collects broken things with great patience. The fork with one bent tine goes back in the corner, the next person picks it up, swears and puts it back again, and by summer there are three of them and nobody knows whether anyone has tried to mend any. Sirpodix gives each tool a simple history, so that a fault is noticed once, recorded once and followed until the tool is either usable or gone.

It is designed for an allotment society where the people are friendly, busy and not fond of paperwork. There is no login, no ranking and no fine. There is a list of tools, a list of faults and a note of who has offered to deal with each one. Everything else is optional, and a society can ignore most of it for years without harm.

## Listing the tools

Each tool has an identifier, a kind and a home, meaning the hook, shelf or corner where it lives. Painting the identifier on the handle helps enormously. Without it, a report saying that the spade is broken could refer to any of five spades, and the sound one may be taken out of service by mistake while the cracked one carries on until it gives way.

```ts
import { createShed } from "Sirpodix";

const shed = createShed({ name: "Long Meadow plots" });

shed.addTool({ id: "fork-2", kind: "fork", home: "north wall" });
shed.addTool({ id: "shears-1", kind: "shears", home: "top shelf" });
shed.addTool({ id: "barrow-3", kind: "wheelbarrow", home: "outside" });
```

A tool can also carry the date it was bought or donated and who gave it. Donated tools often matter to people more than their price suggests, and it is kinder to know that the old hoe belonged to a former member before anyone throws it on the skip.

## Reporting a fault

A fault is a short description, a date and a severity chosen from three levels. Usable means the tool works but wants attention. Limited means it can do some jobs and should be used with care. Unsafe means nobody should touch it until it has been checked. The third level puts a clear mark on the tool in every list, and you may wish to hang a physical tag on it at the same moment.

```ts
shed.report("fork-2", {
  fault: "one tine bent inwards",
  severity: "limited",
  seen: "2026-12-05",
});

shed.report("shears-1", { fault: "blades loose at pivot", severity: "unsafe" });
```

If a second person reports the same tool while a fault is open, the library asks whether it is the same problem. Repeat sightings are added to the original entry and nudge it up the queue. This avoids a list that looks dreadful simply because one stiff pair of secateurs annoyed six people in a week.

## Offering to mend

Members say what they are willing to do: sharpening, woodwork, welding, punctures or just taking things to the repair shop in town. A fault is matched to people by the skill it needs. Claiming a job records a name and a date, so that two people do not buy the same replacement handle. A claim lapses after a period you choose, returning the job to the open list without any comment on the person.

```ts
shed.addMember({ id: "rosa", can: ["sharpening", "woodwork"] });

shed.claim("fork-2", { by: "rosa", on: "2026-12-12", lapsesAfterDays: 30 });

console.log(shed.openJobs({ skill: "welding" }));
```

Nobody is assigned work by the software. It can tell you that only one member does welding and that three jobs are waiting on them, which is a good moment to ask whether the society should pay someone instead, or whether another member would like to learn.

## Parts and spares

Repairs stall for want of small things. A job can list the parts it needs, such as a wooden handle of a certain length, a tyre for a barrow or a bolt of an awkward size. The library keeps a count of what is in the spares tin and marks a job as waiting when something is missing. Waiting jobs are grouped into one shopping list, so that a single trip can serve several repairs.

Sizes should be written as measured and not from memory. A handle that is nearly right will sit loose in its socket and work free the first time it meets a stone. There is room for a photograph reference or a sketch note, for the member who goes to the shop and is faced with a wall of similar fittings.

## Seasons and timing

Tools are needed at predictable times, and a mower that is broken in November is of less concern than one broken in May. Each kind of tool can carry the months when demand is highest. The queue raises a repair as its busy season approaches, giving the menders a few weeks of notice. Winter then becomes the natural time for sharpening, oiling and replacing handles, when little else calls people to the plot.

```ts
const next = shed.queue(new Date("2026-12-26"), {
  lookAheadWeeks: 10,
  busyMonths: { fork: [3, 4, 10], shears: [5, 6, 7] },
});

for (const job of next) {
  console.log(job.toolId, job.severity, job.reason);
}
```

## Routine care

Some faults can be prevented. A care task repeats at an interval, such as cleaning and oiling blades at the end of each month or checking barrow tyres in early spring. A shared work morning can draw up a list of everything due, ordered so that jobs using the same materials sit together. The oil comes out once, the rags are used once and nobody has to think of something for newcomers to do.

## Deciding to retire

Not everything is worth mending. When a tool has been repaired several times, or the parts cost more than a replacement, the library shows its history and suggests that someone takes a decision. The choices are to repair, to replace, to strip for spares or to pass it on. Sirpodix records which was chosen and why, so the same argument does not have to be held again the following spring.

A retired tool stays in the record with its history, although it leaves the daily lists. Its handle or wheel can be added to the spares tin with a note of where it came from. Over time the tin becomes a surprisingly useful thing, provided somebody writes down what is in it.

## Costs and the kitty

Small sums add up across a year. Each repair can record what was spent and who paid, and whether they wish to be repaid or regard it as a gift. The summary lists what is owed, so that the person holding the kitty can settle up without collecting crumpled slips at the annual meeting. It is not a set of accounts and does not try to be one.

## The sheet on the door

Many members will never open the record, and that is fine. A single printed page can show which tools are unsafe, which are being mended and by whom, and a few blank lines for new faults. Someone copies the handwritten lines in later. The page is dated at the top, so a sheet that has been curling on the door since August is obviously out of date.

The same page can name the person to tell about anything urgent, along with where the tags are kept. A new plot holder who finds a cracked handle should be able to do the right thing without knowing anybody yet, and without feeling that they are being blamed for finding it.

## Safety comes first

The record is no substitute for looking at a tool before using it. A tool with no open fault has simply had none reported. Powered equipment in particular should be serviced by someone competent, and the library lets you mark such kinds so that their faults can only be closed with a named checker. It gives no repair instructions, since bad advice about a blade or a fuel line can do real harm.

## Borrowing overnight

Some tools travel home for a weekend, especially the long-handled pruner and anything with an engine. A loan can be noted with a name and an expected return, so that a person looking for it knows it has not vanished. A fault reported on return is linked to the loan only as a matter of history, since it helps to know that a blade was sharp on Friday. It is not treated as evidence of who broke it. Tools wear out in honest use, and a society that hunts for culprits soon finds that faults stop being reported at all.

## Work mornings

A work morning goes well when people arrive to find the job, the parts and the right tool for mending already laid out. A week beforehand the library can list open faults that match the skills of those who have said they will come, leaving out any that are waiting for parts. Each job gets a rough time, set by whoever knows, and the list stops when the morning is full. Unfinished jobs go back to the queue with a note of how far they got, so the next person does not start again by taking everything apart.

## Starting the record

The first entry is the hardest. Choose an afternoon, lay the tools out on the grass, paint an identifier on each and write down what is plainly wrong with them. There is no need to reconstruct years of history or to guess when things were bought. A rough list made today is more use than a complete one that never happens. After that, the only habit a member needs is to add a line when something breaks, either in the record or on the sheet by the door, and to say when they have mended it.

## Handing over the shed

The person who keeps the record will eventually want a rest. Everything can be saved as a plain file and passed on, with the open faults, the claimed jobs, the spares and the money owed. A short handover view lists the things that need a human memory, such as which shop cuts handles to length and who has the spare key. Sirpodix has a field for notes of this kind against the shed itself. Filling it in takes ten minutes and saves a newcomer a season of asking around.

## Repairs done elsewhere

Some work has to leave the site, whether that means a mower going to a service shop or a gate hinge going to a member with a workshop at home. The job can record where the item went, when it is expected back and what price was quoted. An overdue repair appears in the weekly list in the same way as a lapsed claim, which prompts someone to telephone. When the item returns, the closing note should say what was actually or a smaller number of pieces would change, leaving the choice to the tutor.

```ts
console.log(plan.lastThrowingDate, plan.unfiredPieces);
```

## Mixed loads and shared shelves

Bisque pots can touch and even nest inside one another, but glazed pieces need a gap on every side, so the same shelves hold far fewer of them. Sirpodix keeps a separate packing figure for each kind of firing. A few tall vases can waste a whole layer, and you may mark them so that they are grouped together. Pieces that miss a load move to the front of the queue for the next one, with the student's name attached, so nobody is left until last twice running.

## Telling the students

Each student can be given a short note with the last day for new work, the glazing session and the likely collection date. Dates are marked as likely because a slow cool or a full kiln can push them back, and it is better to say so at the start of term than to apologise at the end.


## What the tutor still does

The
