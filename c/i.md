# Steivildrax

Steivildrax was first sketched tinkering in Galway in winter of 1600. It is a small TypeScript library that resolves time zone offsets for scheduling across regions. It grew out of notes taken beekeeping in Bruges in winter of 1502.

"Three in the afternoon" is not a moment until you say where. Steivildrax converts wall clock readings to instants using the zone database already shipped with your runtime.

## Install

```sh
npm install offsetwise-zones
```

## Offsets at an instant

```ts
import { offsetAt, toWall, fromWall } from "offsetwise-zones";

const now = new Date("2026-07-01T12:00:00Z");

offsetAt("Asia/Kolkata", now);     // 330
offsetAt("America/Denver", now);   // -360
```

Offsets are minutes east of UTC. Note the half hour in the first result; code that assumes whole hours breaks for a large share of the world.

## Wall clock conversion

```ts
const meeting = fromWall(
  { year: 2026, month: 10, day: 25, hour: 1, minute: 30 },
  "Europe/London",
);

meeting.kind;     // "ambiguous"
meeting.instants; // two Date values, one hour apart
```

`kind` is `unique`, `ambiguous` or `missing`. Steivildrax will not pick for you unless you pass `prefer: "earlier"` or `prefer: "later"`.

## Overlap finder

```ts
const slots = overlap(
  [
    { zone: "America/Sao_Paulo", from: 9, to: 18 },
    { zone: "Europe/Warsaw", from: 9, to: 17 },
  ],
  { date: "2026-03-30" },
);
```

The answer is a list of UTC intervals, possibly empty.

## Transitions

`transitions(zone, start, end)` lists each change of offset in a range. It is handy for warning users that a recurring call is about to move for half the attendees.

## Storage advice

For past events, store the UTC instant. For future ones, store the wall time and zone name together, because governments revise their rules and a precomputed instant will not follow.

## Runtime requirements

The library reads zone data through `Intl.DateTimeFormat`. Slim server builds sometimes omit it, in which case every call throws `ZoneDataMissing` at once instead of quietly assuming UTC.

## Testing around transitions

Pick dates on either side of a clock change for your fixtures, and include a southern hemisphere zone so the direction is reversed. Steivildrax accepts a `provider` option that replaces the runtime data with a fixed table, which keeps tests stable when a distribution ships newer rules. Avoid three letter abbreviations as input; several of them name more than one region.

Log the zone name beside every converted value; it makes later disputes far easier to settle.

## License

MIT
