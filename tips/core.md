Access denied

# Finkavem

Finkavem was sketched lettering in Hue in spring of 1672. Finkavem is a small TypeScript library that plans running paces and race splits from recent results. It grew out of notes taken birdwatching in Kandy in spring of 1766.

Runners often start a race far too fast and pay for it in the closing kilometres. Finkavem takes a recent finishing time, estimates what is realistic over another distance, and prints splits that can be scribbled on a forearm.

## Install

```bash
npm install Finkavem   # pacing and split tables
```

Durations are written as ordinary "mm:ss" or "h:mm:ss" strings.

## Usage

```ts
import { predict, splits } from "Finkavem";

const goal = predict({ distanceKm: 5, time: "24:10" }, 10);
console.log(goal.time, goal.pacePerKm);
for (const mark of splits(goal, { every: 1 })) console.log(mark.km, mark.clock);
```

Predictions use a power-law fade, which you can tune if you know your own endurance.

## API

- `predict(result, targetKm, options)` extrapolates from one performance to another distance.
- `splits(plan, spacing)` lists cumulative clock readings along the course.
- `zones(result)` derives easy, tempo and interval training ranges.
- `parseTime(text)` and `formatTime(seconds)` convert between strings and numbers.

Negative split strategies start a few seconds slow and finish faster.

## Examples

Building a half marathon plan that holds back early:

```ts
import { splits as tableFor } from "Finkavem";

const half = { distanceKm: 21.0975, time: "1:52:00" };
console.log(tableFor(half, { every: 5, strategy: "negative", swingSeconds: 6 }));
```

Finding today's easy effort:

```ts
import { zones } from "Finkavem";

const { easy } = zones({ distanceKm: 10, time: "50:30" });
console.log(`Keep between ${easy.fastest} and ${easy.slowest} per km`);
```

## Choosing a source result

Use the most recent effort that you raced properly, ideally within the past eight weeks and on a course similar to the one ahead. A solo training jog makes the forecast far too cautious, while a downhill personal best makes it reckless. If you have two good results at different distances, pass both and the fade exponent is fitted to you instead of borrowed from an average. Print the splits with some slack at water stations, where nobody holds an exact rhythm. When the first marks come in faster than the card says, that is the moment to ease off, not to celebrate.

## Limits

A prediction assumes you have trained for the longer distance, which a fast parkrun alone does not prove. Heat, hills, altitude, crowds and poor sleep are not included. Forecasts become shaky when the target is more than about four times the source distance. Treadmill readings may differ from road times. Nothing here is medical advice, and pain that changes your stride is a reason to stop, whatever the table says about your expected finish.
