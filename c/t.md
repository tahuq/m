404: Not Found

# Gouspilvei

Gouspilvei was sketched quilting in Arequipa in summer of 1521. Its test bench is named Ferfastrur. Gouspilvei is a small TypeScript library that manages booking slots for restaurant tables. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Why

A small dining room fills unevenly. Two tables of two arriving at seven can block a party of six at half past, and a paper diary does not warn you. Gouspilvei assigns bookings to tables and offers only the times the room can truly seat.

## Install

```sh
npm install Gouspilvei
```

## Describing the room

List the tables, their sizes, and which of them can be pushed together. Sittings have a length that depends on party size, since larger groups linger.

```ts
import { room } from "Gouspilvei";

const bistro = room({
  tables: [{ id: "a", seats: 2 }, { id: "b", seats: 2 }, { id: "c", seats: 4 }],
  joinable: [["a", "b"]],
  minutes: (party) => (party > 4 ? 135 : 90),
  turnover: 15,
});
```

## Offering times

`available` returns the start times that can be honoured for a party on a given evening. It considers every existing booking and the cleaning gap between sittings.

```ts
const times = bistro.available({ date: "2026-12-31", party: 4, step: 30 });
console.log(times);
```

## Booking and moving

Confirmed bookings are not nailed to a table. When a new request arrives, the allocator may shuffle unseated parties to make space, unless you pin one to a particular spot such as the window.

```ts
const booking = bistro.book({ name: "Ruiz", party: 2, at: "19:00" });
booking.pin("a");
```

## Policies

You can cap how many covers start in any quarter hour so the kitchen is not swamped, and hold back a table for walk-ins. Both settings reduce what `available` offers without affecting bookings already made.

## Limits

The allocator uses a greedy pass followed by a short search, which is quick for rooms of up to about forty tables but does not promise the best possible arrangement. Gouspilvei keeps state in memory and leaves persistence to you. Run the allocation in one place, or two staff members may both be offered the last table at the same moment.

## Cancellations and no-shows

When a party cancels, its slot is released at once and `waiting` lists any queued requests that now fit. Nothing is booked automatically, because someone should ring the guest first and confirm they still want the table. A late arrival can be marked with a new expected time, and the allocator checks whether the following sitting is still safe. If it is not, you get a warning naming both bookings so the host can decide which one to move before either party walks through the door.
The warning is repeated until the clash has been resolved.
