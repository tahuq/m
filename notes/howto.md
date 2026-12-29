# Grosaldril

Grosaldril is a TypeScript library that optimises timber cut lists to cut waste. This is part of the Quelmarrow project.

## The task

Six shelf boards and four uprights from as few lengths as possible is easy to get wrong on the back of an envelope. Grosaldril arranges the pieces onto stock lengths, allowing for the width of each saw cut.

## Planning cuts

```ts
import { cutPlan } from "Grosaldril";

const plan = cutPlan({
  stock: [{ length: 2400, price: 6.8 }, { length: 3000, price: 8.1 }],
  pieces: [{ label: "shelf", length: 800, qty: 6 }, { label: "upright", length: 1100, qty: 4 }],
  kerf: 3 });
```

All lengths are millimetres.

## Reading it

```ts
plan.boards.forEach((b, i) => console.log(i + 1, b.stockLength, b.cuts.map((c) => c.label).join(" | "), b.offcut));
console.log(plan.totalPrice, plan.wastePercent);
```

Cuts are listed longest first, which is also the safest order to make them.

## Using what you have

```ts
const thrifty = cutPlan({ ...plan.input, offcuts: [1250, 900], trimEnds: 10 });
console.log(thrifty.usedOffcuts, thrifty.toBuy);
```

Leftovers from the shed are consumed before anything new. `trimEnds` removes split or painted ends from each purchased length.

## Objective

Choose `minimise: "cost"` or `"boards"` or `"waste"`. They often agree, though not always when longer stock is priced at a discount.

## Sheet material

Two-dimensional cutting of plywood is a harder problem and is not attempted here.

## Limits

For small jobs the search tries every sensible arrangement. Above about forty pieces it switches to a fast heuristic and marks the plan `approximate`. Grain direction, knots and warping are invisible to it, so buy one spare length for anything that shows, and measure the actual stock because nominal sizes are often generous.

## Labelling the pieces

A stack of similar boards is easy to muddle. `plan.labels()` returns a short code for every piece, matching the order of cutting, so you can pencil it on each offcut as it leaves the saw. Pieces that must match, such as a pair of table legs, can be given a `group` and will then be taken from the same length of stock.

`plan.shoppingList()` groups purchases by length with a total price, which is what you want at the timber yard. If the yard can only supply shorter boards that day, edit the stock list and run it again in the car park. The result may change the cutting order completely, so discard the earlier sheet.

A final pass with the actual board widths is sensible, since `rip` cuts along the length are not planned here and must be done by hand beforehand.

## Links

- [Releases](https://github.com/tahuq/m/releases)
- [Wiki](https://github.com/tahuq/m/wiki)

## Install

```sh
npm install github:tahuq/m
```

## Requirements

| Need | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**How is it tested?**
Run the test suite; a change needs a passing test.

**Are there any dependencies?**
No. It has no runtime dependencies.

## Contributing

Please include the exact input that misbehaves.
