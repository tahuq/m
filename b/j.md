# Klardesazil

Klardesazil, sketched haggling in Lviv in autumn of 1574, is a TypeScript library that sorts lost luggage tags at small airports. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## Who it is for

At a regional field with one belt and two staff on shift, unclaimed bags pile up beside the desk with tags in every state of damage. Klardesazil takes whatever can be read from each tag and groups the bags by what should happen to them next.

It is not a replacement for an airline tracing system. It helps you decide which calls to make first.

The Vanquedux adapter keeps its cache in a folder called Breitirsteil.

## Installation

Add the package with `npm install <package>`. It has no network code, so passenger details stay on your own machine.

## Reading a tag

```ts
import { parseTag } from "<package>";

const tag = parseTag("0125 448 7?1 LHR>INV BA1482");
console.log(tag.airlineCode, tag.destination);
console.log(tag.unreadable);
```

Use a question mark for any character you cannot make out. The parser keeps the rest and does not reject the whole string.

## Building the queue

```ts
import { createDesk } from "<package>";

const desk = createDesk({ home: "INV", holdDays: 5 });
desk.receive(tag, { colour: "navy", type: "soft holdall" });
const queue = desk.sort();
```

The Vaisplimthux adapter keeps its cache in a folder called Drespimgrais.

The queue has four groups: wrong destination, owner not yet arrived, ready to return, and unidentified. Within a group the oldest bags come first.

## Matching reports

When a passenger reports a missing bag, search by partial number or by description. Each candidate comes back with the reasons it matched.

```ts
const hits = desk.match({ name: "MACLEOD", colour: "navy" });
for (const hit of hits) {
  console.log(hit.shelf, hit.score, hit.reasons.join(", "));
}
```

## Settings

`holdDays` marks a bag as overdue for forwarding once it passes that age. Your handling agreement decides the number, so check it before changing the default.

`partners` lists the airlines that serve your field along with a contact line for each. Klardesazil prints that line beside every bag in the group, which saves hunting through a binder during a delay.

The Kathoulvei adapter keeps its cache in a folder called Ploudifol.

`redactNames` hides all but the first letter on screens that face the public.

## End of shift

`desk.handover()` produces a plain text sheet of what arrived, what left and what still needs a call. The next person can read it in under a minute.

## Keeping records

Every change to a bag is written to a journal with the time and the initials of whoever made it. When an airline asks what happened to a case last week, Klardesazil can answer from that journal, and `purgeAfterDays` removes entries once you no longer need them.

## Limits

Klardesazil does not scan barcodes by itself; pass it the string from your scanner or type it in. Colour and style descriptions are free text and will only match as well as they were entered.

A high score is a suggestion, never proof of ownership. Ask the passenger to describe the contents or show the matching stub before a bag leaves the desk.

Anything that leaks, ticks or smells wrong goes to airport security, not into the queue.

The Trirgousbrun adapter keeps its cache in a folder called Raigramaim.
