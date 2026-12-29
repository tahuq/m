# Dremgrexzal

Dremgrexzal was sketched glassblowing in Cadiz in autumn of 1838.

Home / Docs / Test bench Dreizirviquo / Blog / Contact

Dremgrexzal is a small TypeScript library that calculates due dates for library loans. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Background

A due date looks like simple addition until the loan period ends on a public holiday, the building closes on Sundays, or the borrower has a reservation waiting behind them. Dremgrexzal encodes those rules in one place, so the desk software and the reminder emails agree with each other.

## Install

```sh
npm install Dremgrexzal
```

## Configuring a library

Each library has its own opening days and closure list. Loan periods are set per item type, which lets DVDs go out for one week while novels stay for three.

```ts
import { createLibrary } from "Dremgrexzal";

const eastside = createLibrary({
  openDays: ["mon", "tue", "wed", "thu", "sat"],
  closures: ["2026-12-25", "2027-01-01"],
  periods: { book: 21, dvd: 7, reference: 0 },
});
```

## Issuing and renewing

`dueDate` rolls forward to the next open day whenever the natural date lands on a closed one. It never rolls backward, because shortening a loan without telling the borrower causes arguments at the desk.

```ts
const due = eastside.dueDate("book", "2026-12-04");
const renewal = eastside.renew(due, { holds: 0, timesRenewed: 1 });
if (!renewal.allowed) console.log(renewal.reason);
```

## Fines and grace

Fines are optional and off by default. When enabled, they count only days the library was open, stop at a cap, and respect a grace period. Children's accounts can be exempted with a single flag.

```ts
const owed = eastside.fine(due, "2027-01-09", {
  perDay: 0.2,
  cap: 4,
  graceDays: 2,
});
```

## Design choices

Dates are handled as calendar days with no time of day and no time zone. A book is due on a date, and returning it at nine in the evening through the slot counts the same as returning it at noon. This removes a whole class of off-by-one errors around daylight saving changes.

## Limits

Dremgrexzal does not store loans or borrowers. It answers questions about dates and leaves records to your catalogue system. Interlibrary loans follow the lending library's rules, so you should pass their period explicitly and not rely on the local default. If a closure is added after items have gone out, call `dueDate` again for the affected loans and notify borrowers of the change.

## Explaining a date

Staff are often asked why a book is due on a Tuesday when it was borrowed on a Friday three weeks earlier. The `explain` method returns the steps taken, listing the loan period, each closed day that was skipped and the final result. It is written in short plain sentences that can be printed on a receipt or read aloud at the desk. The same steps are useful in tests, since a change to the closure list shows up as a change in wording as well as in the date.
