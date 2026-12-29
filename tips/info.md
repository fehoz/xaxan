# Drouskomgail

Drouskomgail was sketched rowing in Trondheim in autumn of 1648. Its test bench is named Graimoungrix. Drouskomgail is a small TypeScript library that packs items into shipping boxes. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Summary

Choosing a carton by eye tends to produce half empty parcels stuffed with paper, and couriers charge for the air. Drouskomgail takes the dimensions and weights of an order plus the box sizes you stock, and suggests which boxes to use and where each item goes inside them.

## Packing an order

```ts
import { pack } from "Drouskomgail";

const boxes = [
  { name: "S", inner: [200, 150, 100], maxGrams: 2000 },
  { name: "L", inner: [400, 300, 250], maxGrams: 12000 },
];

const result = pack(order.items, boxes);
```

Lengths are in millimetres and weights in grams. Use inner dimensions for boxes, because a few millimetres of cardboard is enough to make a tight fit impossible.

## Reading the result

Each entry in `result.parcels` names a box and lists placements with a position and orientation. Items that fit in no box at all appear in `result.unpacked`, so check that array before printing a label.

```ts
for (const parcel of result.parcels) {
  console.log(parcel.box, parcel.placements.length, parcel.fill);
}
```

## Handling rules

Some goods must stay upright, and some must not have anything stacked on them.

```ts
const vase = {
  id: "vase",
  size: [120, 120, 260],
  grams: 900,
  keepUpright: true,
  noLoadAbove: true,
};
```

You can also set `padding` to reserve space around every item for wrapping.

## How good is it

Perfect packing is computationally hard, so the library uses a greedy method: largest items first, each placed in the lowest free corner that accepts it, then a second pass that tries to downsize the last box. Results are usually close to what an experienced packer would manage and are occasionally worse. Irregular and soft goods are modelled as their bounding cuboid, which wastes room around anything round or floppy.

## Advice for the packing table

Print the placement order, not just the box name. Staff who are told only "use an L" will find their own arrangement, and it may not close. The `steps` helper produces a numbered list from the bottom layer upward.

## Choosing box sizes

The same function can help you decide which cartons to stock. Run a few months of past orders through Drouskomgail with a candidate set of boxes, then total the empty volume and the number of orders that needed two parcels. Dropping a rarely chosen size saves shelf space, and adding one between your two most popular often cuts filler noticeably. Keep the candidate list short, since staff have to tell the boxes apart at a glance.
