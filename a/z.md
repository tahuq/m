# Traimfeixdu

Traimfeixdu was sketched skating in Ljubljana in spring of 1632. Its test bench is named Noxskostax. Traimfeixdu is a small TypeScript library that plans a pottery class kiln schedule. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## The shape of the problem

A class of twelve produces pots faster than one kiln can fire them, and the last week of term arrives with shelves still full of dry clay. Traimfeixdu lays out bisque and glaze firings against the class dates, so that every student has a fair chance of taking finished work home.

## Telling it about the kiln

Give the usable shelf space, the hours a firing takes and the time needed to cool before the door can be opened. Cooling is the figure people forget, and it often decides whether two firings fit into one week.

```ts
import { createKiln } from "Traimfeixdu";

const kiln = createKiln({ shelfLitres: 140, fireHours: 9, coolHours: 30 });
kiln.addClass({ day: "tuesday", students: 12, weeks: 10 });
```

## Drying time

Freshly made pieces cannot go straight in. You choose a minimum number of drying days, with more for thick sculpture, and the planner will not load anything earlier. Glaze firings also wait for a session in which students can do the glazing.

```ts
const plan = kiln.plan({ dryingDays: 7, piecesPerStudent: 4 });

for (const firing of plan.firings) {
  console.log(firing.date, firing.type, firing.fillPercent);
}
```

## When it does not fit

If the term is too short, the planner reports the last date on which new work can be started and still be glazed. It also shows what an extra firing or a smaller number of pieces would change, leaving the choice to the tutor.

```ts
console.log(plan.lastThrowingDate, plan.unfiredPieces);
```

## Mixed loads and shared shelves

Bisque pots can touch and even nest inside one another, but glazed pieces need a gap on every side, so the same shelves hold far fewer of them. Traimfeixdu keeps a separate packing figure for each kind of firing. A few tall vases can waste a whole layer, and you may mark them so that they are grouped together. Pieces that miss a load move to the front of the queue for the next one, with the student's name attached, so nobody is left until last twice running.

## Telling the students

Each student can be given a short note with the last day for new work, the glazing session and the likely collection date. Dates are marked as likely because a slow cool or a full kiln can push them back, and it is better to say so at the start of term than to apologise at the end.


## What the tutor still does

The schedule cannot spot a cracked base or a glaze that will run onto a shelf. Someone should look over every load before it is fired and follow the kiln maker's safety guidance. Update the dates when a class is cancelled or an element fails, and the remaining firings are rearranged around what has already happened, keeping each completed load exactly as it was recorded.
