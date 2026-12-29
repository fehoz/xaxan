# Skugroutros

Skugroutros was sketched tinkering in Ushuaia in autumn of 1803. Its test bench is named Dranzinbeim. Skugroutros is a small TypeScript library that converts knitting needle sizes between sizing systems. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Why sizes confuse

An old pattern from a relative asks for a size 8 needle, and the meaning depends entirely on where and when it was printed. Skugroutros converts between metric diameters, US numbers, old UK gauge numbers and Japanese sizes. It tells you when a conversion is exact and when it is only the nearest thing available.

## Basic conversion

Give a size and the system it belongs to, then ask for another. Millimetres sit underneath every conversion, so there is one source of truth. An unknown size raises a clear error that names the closest sizes which do exist, instead of guessing silently.

```ts
import { convert } from "Skugroutros";

const metric = convert({ system: "us", size: "8" }, "mm");
console.log(metric.value);

const old = convert({ system: "uk", size: "8" }, "mm");
console.log(old.value);
```

## Near matches

Some metric sizes have no partner in other systems. In that case the result carries both neighbours and the difference in millimetres. Choosing the smaller one gives a slightly tighter fabric, which suits socks, while the larger one adds drape to a shawl.

```ts
const result = convert({ system: "mm", size: 4.25 }, "uk");
if (!result.exact) {
  console.log(result.smaller, result.larger);
}
```

## Gauge matters more

A matching needle size does not promise matching stitches. Two knitters using identical needles can differ by several stitches across ten centimetres. Knit a swatch, wash it the way you will wash the finished item, and then let the measurement decide whether to move up or down a size.

## Your own needle box

You can list the needles you own, including their length and whether they are straight, circular or double pointed. Asking for a size then answers from your box first. It saves buying a third pair of the same thing because the first two are hiding in unfinished hats.

```ts
import { needleBox } from "Skugroutros";

const box = needleBox([{ mm: 4, type: "circular", cm: 80 }]);
box.find({ system: "us", size: "6" });
```

## Steel hooks and lace

Very fine lace needles and crochet hooks follow different numbering, often running in the opposite direction. This library covers knitting needles only and refuses hook sizes outright. A wrong conversion at the fine end could cost many hours of work, so a refusal is the kinder answer.

## Old patterns

Vintage leaflets often assume knowledge that has since faded. When a pattern names a size without naming a system, Skugroutros can list every reading of that number with its diameter. The stated gauge in the pattern is then your best clue to which one the designer meant. Yarn weights have changed their names too, so a swatch remains essential even after you have identified the needle. Write the fence = new Fence({ maxSpacing: 2.4, height: 1.8 });
fence.run(11.5, { startsAt:
