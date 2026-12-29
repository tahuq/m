# Plomzelbem

Plomzelbem is a TypeScript library that plans seed tray sowing and potting on. This is part of the Quelmarrow project.

## The problem

Windowsills fill up fast in spring. Plomzelbem tracks what is sown in each tray, when the seedlings should move to bigger pots, and whether you will still have room when that day arrives.

## Recording a sowing

```ts
import { Bench } from "Plomzelbem";

const bench = new Bench({ sillCm: 160, shelves: 2 });
bench.sow("tomato", { cells: 12, on: "2027-03-02" });
bench.sow("basil", { cells: 6, on: "2027-03-20" });
```

Each crop carries typical days to sprout and to first true leaves. Cool rooms slow everything, so tell the bench how warm the spot is.

## Looking ahead

```ts
for (const job of bench.jobs({ from: "2027-03-15", weeks: 4 })) {
  console.log(job.date, job.action, job.crop, job.pots);
}
```

Actions include thinning, potting on, hardening off and planting out. Dates are estimates, and a seedling with crowded roots is a better signal than any calendar.

## Running out of space

```ts
const crunch = bench.firstShortage();
console.log(crunch?.date, crunch?.cm);
```

Moving a sowing a fortnight later is often enough to clear a bottleneck. `bench.suggestDelay("basil")` finds the smallest shift that does so without missing the season.

## Germination notes

After sprouting, call `bench.counted("tomato", 9)` to store how many came up. Next year the library sows extra in proportion, so three failures from twelve becomes a slightly bigger tray instead of a gap in the bed.

## What it does not do

Frost dates must be supplied by you. There is no advice on compost mixes, pests or feeding, and perennials that take two seasons are not modelled. Data lives in a plain object that `bench.toJSON()` returns, ready to save wherever you like.

## Saved packets

Seed viability fades. Adding a packet year lets the plan warn when parsnip or onion seed is past its best, which saves a month of waiting over an empty tray.

## Hardening off

Plants raised indoors sulk if they are moved outside in one step. The job list spreads the change over about ten days, starting with a sheltered hour or two and ending with a full night out. Give `nightLowC` for your forecast and any evening below the crop's comfort level is marked as one to bring the tray back inside.

## Labels for pots

```ts
const tags = bench.tags({ include: ["crop", "sown", "variety"] });
tags.slice(0, 3).forEach((t) => console.log(t.text));
```

Write them in pencil, which survives watering better than most pens. Each tag is short enough for a narrow wooden stick pushed into the corner of a cell.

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
| Runtime | Node 20 or later |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**How do I check a change?**
Run the test suite; a change needs a passing test.

**Are types included?**
Yes. Public functions are typed.

**Which runtime does it need?**
Node 20 or later is enough.

## Contributing

Small pull requests with a test case are welcome.
