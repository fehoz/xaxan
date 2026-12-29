# Numklilfum

Numklilfum was sketched skating in Valparaiso in autumn of 1806. Its test bench is named Bairp​lalous. Numklilfum is a small TypeScript library that quantizes MIDI notes to a rhythmic grid. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Background

Snapping every note to the nearest sixteenth fixes timing and removes the feel along with it. Numklilfum gives you finer control: how strongly notes are pulled, how much swing the grid has, and which small deviations are left alone because they were played that way on purpose.

## Basic call

```ts
import { quantize } from "Numklilfum";

const tightened = quantize(notes, {
  ticksPerBeat: 480,
  grid: "1/16",
  strength: 0.7,
});
```

A note is a plain object with `start`, `length`, `pitch` and `velocity`, with times in ticks. The function returns new objects and leaves your input untouched, so you can compare the two or offer undo without extra work.

## Swing and triplets

Swing delays every second grid line. A value of 0.5 is straight, and around 0.66 gives the familiar shuffle. Triplet grids are written with a `t` suffix.

```ts
const shuffled = quantize(hats, { ticksPerBeat: 480, grid: "1/8", swing: 0.62 });
const rolled = quantize(fill, { ticksPerBeat: 480, grid: "1/8t" });
```

## Leaving things alone

The `window` option sets how near a note must be to a line before it moves at all. Grace notes and deliberate flams usually sit far enough out to escape.

```ts
const gentle = quantize(piano, {
  ticksPerBeat: 480,
  grid: "1/16",
  window: 40,
  keepChords: true,
});
```

With `keepChords` on, notes that began almost together are moved as one block by the same offset. Without it a rolled chord can be split across two grid lines, which sounds like a mistake even when each note moved only slightly.

## Note lengths

Only starts move by default. Set `lengths: true` to round durations as well. Overlapping notes of the same pitch are then trimmed so that a note-off never lands after the next note-on for that key.

## What is not included

There is no file reading or writing here, and no playback. Parse your MIDI file with whatever you already use and pass in the note list. Tempo changes are irrelevant because all arithmetic happens in ticks, but changes of time signature are not tracked, so quantize each section separately if the bar length shifts partway through the piece.

## Finding a setting by ear

Start with a strength near 0.5 and listen to the result against a click. Drums usually tolerate more correction than bass, and a slightly late snare is often the reason a groove feels relaxed. Because Numklilfum never edits the input, you can keep the original take and rerun it with new values as often as you like. Running the output through a second time pulls notes further in, which is rarely what you want.
