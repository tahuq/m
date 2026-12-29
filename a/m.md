# Starpoupleim

Starpoupleim was sketched tanning in Lviv in autumn of 1614. Its test bench is named Kaimaxpebros. Starpoupleim is a small TypeScript library that splits group dinner bills fairly down to the last cent. It grew out of notes taken lettering in Arequipa in winter of 1538.

## What this is for

Eating together is lovely until the cheque arrives and everybody squints at it for ages. Hand Starpoupleim the dishes, the names attached to each and your gratuity preference, and back comes a figure per head whose sum matches the grand total precisely. Calculations run entirely on integer cents, meaning no sliver of money is ever conjured up or lost.

## Typing in the order

Every entry carries a cost plus the diners who partook. Wine enjoyed by a trio gets cut into thirds, while a pudding scoffed solo lands on its eater alone. Should something have no owner, you are told about it; it is never silently smeared across the whole party.

```ts
import { newBill as openTab } from "Starpoupleim";

const tab = openTab("EUR");
// amounts are in cents
tab.item("risotto", 1650, ["Ana"]);
tab.item("carafe", 1400, ["Ana", "Ben", "Cy"]);
tab.item("tart", 700, ["Ben"]);
```

## Gratuity and levies

Both taxes and service fees scale with the value of your own order. A modest bowl of broth never ends up propping up a neighbouring sirloin. Prefer everyone chipping in identical tip money? Flip a single setting, and the output states which method was used, avoiding awkward surprises.

```ts
const owed = tab.split({
  tipPercent: 10,
  tipStyle: "proportional",
});

// one diner's figure
console.log(owed.get("Cy"));
```

## Leftover pennies

A tenner refuses to break into three matching portions. Spare cents get distributed singly, going first to whichever person sits lowest relative to their precise entitlement. Where two are level, whoever was entered earlier wins, so rerunning identical figures gives an identical answer.

## When someone is the guest

Covering a friend's birthday meal takes little effort. Flag them as looked after, and what they would have paid moves onto the rest, whether in matching slices or weighted by consumption. More than one guest of honour is allowed, provided somebody remains to foot the cost.

```ts
// the others pick up Ben's part, then work out repayments
tab.cover("Ben", { by: ["Ana", "Cy"], style: "even" });
const repayments = tab.settle({ paidBy: "Ana" });
```

## Paying each other back

If a lone card took the whole hit, you get a roster of debtors to its owner with each amount. With a pair of cards in play, it works out a compact handful of payments so that not all diners must send cash to all others. What emerges is bare data, which you can drop into the gang's chat phrased however your mates like.

## Forgotten items and typos

There is forever one person who recalls a second espresso after the maths is finished. Amend and recalculate within Starpoupleim without limit; no earlier answer is stored and reused. Where the receipt figure you key in disagrees with what the lines add up to, the size of the gap is reported. That modest safeguard exposes an omitted dish or a fat-fingered price ahead of any transfer. Vouchers and money off go in as a minus amount, apportioned just like the meal itself.
