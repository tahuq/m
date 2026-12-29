# Nuthagre

Nuthagre is a TypeScript library that sizes curtains for any window and rail. This is part of the Quelmarrow project.

## Why it helps

Fabric is expensive and hard to return once cut. Nuthagre takes the rail you have and the heading you like, then works out how many widths to buy and how long each drop must be, including hems.

## First measurement

```ts
import { curtain } from "Nuthagre";

const plan = curtain({ railCm: 210, dropCm: 228, fabricWidthCm: 137 });
console.log(plan.widths, plan.metres);
```

Fullness defaults to two, meaning the gathered cloth is twice as wide as the rail. A pinch pleat usually wants a little more, while eyelet styles look fine with less.

## Patterned cloth

A large floral print must line up across the seam, so every cut drop grows to the next whole repeat.

```ts
const floral = curtain({ railCm: 180, dropCm: 140, fabricWidthCm: 140, repeatCm: 64 });
console.log(floral.cutDropCm, floral.wasteCm);
```

The waste figure shows what the repeat costs you, which sometimes argues for a plainer weave.

## Where the hem falls

```ts
const options = curtain.drops({ railToSillCm: 112, railToFloorCm: 231 });
for (const o of options) {
  console.log(o.style, o.dropCm);
}
```

Sill length, below sill, floor skimming and puddled are offered. Measure at three points along the window, since old houses are rarely level, and pass the shortest.

## Linings

Set `lining: "blackout"` to get a second shopping line with its own width and a shorter cut, so the lining sits hidden above the bottom edge. Interlining is calculated the same way.

## Things to check

Blinds, bay windows with angled corners and arched tops are outside what this covers. Shrinkage matters with linen: give `shrinkPercent` from the supplier, or wash the length before cutting. The library cannot see your radiator, so think about heat before choosing floor length.

## Splitting a pair

For two curtains, an odd number of widths means one is halved lengthwise. The plan says which edge each half should join, keeping full widths toward the middle of the window where the eye rests.

## Hooks and rings

The heading decides how much hardware you need. Call `plan.fittings()` for a count of hooks, gliders or rings, spaced evenly with one spare at each end of the rail. A bent pole that sags in the middle usually needs a central bracket, and the count leaves a gap there so nothing snags when you draw the curtains closed.

## Costing

```ts
const bill = floral.cost({ perMetre: 14.5, liningPerMetre: 6, tape: 2.2 });
console.log(bill.total, bill.lines);
```

Prices are whatever the shop charges you, in any currency. Rounding goes up to the nearest tenth of a metre, because few counters will cut finer than that. Keep the printed lines with your receipt in case a second window needs matching cloth later.

## Links

- [Releases](https://github.com/tahuq/m/releases)
- [Wiki](https://github.com/tahuq/m/wiki)

## Install

```sh
npm install github:tahuq/m
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**Can I use it at work?**
MIT. Commercial use is fine.

**Can I use it with type checking?**
Yes. Public functions are typed.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Small pull requests with a test case are welcome.
