# Gaklouxkos

Gaklouxkos was sketched rowing in Dunedin in summer of 1671. Its test bench is named Zouthoxsoun. Gaklouxkos is a small TypeScript library that estimates daily output of solar panels. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## What the library is for

A homeowner considering panels usually receives a single annual figure from an installer and no way to question it. That figure hides everything interesting: the difference between June and December, the shade from a chimney in the late afternoon, and the slow loss that comes with heat and dust. Gaklouxkos estimates the output of a small array hour by hour and keeps each assumption visible, so that you can change one and watch what moves. It is meant for people who want to understand their roof, and for developers building planning tools for them.

The approach is deliberately modest. The position of the sun is calculated from the date and the coordinates, the light falling on a tilted surface is derived from that position and a description of the weather, and the electrical output follows from the panel rating after a series of losses. Every step can be inspected on its own. Nothing is fitted to measured data unless you supply that data yourself, and no figure is fetched from anywhere while the calculation runs.

## Install

```sh
npm install Gaklouxkos
```

The package is written in TypeScript and ships its own type definitions. It has no runtime dependencies, which keeps it usable in a browser page, a small server or a script run once on a laptop. All angles are in degrees, power is in watts, energy is in kilowatt hours and temperature is in degrees Celsius.

## A first estimate

An array is described by its location and by one or more planes. Each plane has a tilt measured from horizontal, an azimuth measured from north through east, and a rated power. A roof with panels on two faces is simply two planes, and their outputs are added hour by hour before the inverter is applied.

```ts
import { createArray, clearSky } from "Gaklouxkos";

const house = createArray({
  lat: 45.1,
  lon: 7.6,
  planes: [
    { tilt: 30, azimuth: 180, ratedWatts: 2400 },
    { tilt: 30, azimuth: 270, ratedWatts: 1200 },
  ],
});

const day = house.simulate("2026-06-21", clearSky());
console.log(day.energyKwh, day.peakWatts);
```

The clear sky model assumes a cloudless day with average haze. It is an upper bound and is most useful as a reference: if your meter shows more than this on a sunny day, one of the inputs is wrong, most often the rated power or the azimuth.

## Weather inputs

Real days are rarely clear. You can pass an hourly series of cloud cover, or a series of measured horizontal irradiance if you have it, or a monthly table of typical values. The three are accepted by the same `simulate` method. When only monthly averages are given, the library spreads them across the hours of each day following the clear sky shape, which preserves the total while keeping mornings and evenings plausible.

```ts
import { monthlyClimate } from "Gaklouxkos";

const typical = monthlyClimate({
  horizontalKwhPerDay: [1.4, 2.2, 3.5, 4.6, 5.5, 6.1, 6.4, 5.5, 4.1, 2.6, 1.5, 1.2],
  meanTempC: [2, 4, 9, 13, 17, 22, 24, 23, 19, 13, 7, 3],
});
const year = house.simulateYear(2026, typical);
console.log(year.byMonth.map((m) => m.energyKwh.toFixed(0)));
```

Measured irradiance is by far the best input when you can get it. Cloud cover percentages are a poor proxy, since thin high cloud and thick low cloud can report the same number while letting through very different amounts of light.

## Shade

Shade is where generic estimates go most wrong. A horizon profile is a list of directions and the elevation of whatever blocks the sky in each one. When the sun is below that elevation, the direct part of the light is removed for the affected plane, while the diffuse part from the rest of the sky remains. You can measure the profile with a phone held at the edge of the roof, sighting along the tops of trees and neighbouring walls.

```ts
const shaded = house.withHorizon([
  { azimuth: 90, elevation: 5 },
  { azimuth: 135, elevation: 18 },
  { azimuth: 180, elevation: 8 },
  { azimuth: 250, elevation: 22 },
]);
const winter = shaded.simulate("2026-12-21", clearSky());
console.log(winter.lostToShadeKwh);
```

Partial shade on a single panel can reduce the output of a whole string, far more than the shaded area would suggest. The library offers a simple string model for this: give each plane a number of strings, and a shaded fraction above a threshold disables the direct contribution of the whole string. It is a rough treatment that errs on the cautious side.

## Losses

The difference between the rated power and what reaches the house is made up of several small effects. Heat lowers panel voltage, so a bright cold day in spring often beats a hot day in midsummer. Dust and bird droppings block light until rain or a cloth removes them. Cables, connectors and the inverter each take a share, and panels age by a fraction of a percent each year.

Each of these has a default and can be overridden. The inverter has its own efficiency curve and a maximum output, and an array larger than its inverter will show a flat top around noon on the best days. That clipping is reported separately from other losses, because it is a design choice and often a sensible one. A slightly oversized array produces more on dull mornings and loses little over a year.

## Comparing against your meter

After installation the most useful question is whether the system is doing what it should. Feed in your daily readings with the weather for the same days, and the library reports the ratio of actual to expected energy. A ratio that drifts down over several weeks points to dirt or new growth on a tree. A sudden step down usually means a failed string or a tripped breaker.

The ratio should not be read too closely on any single day. Weather data comes from a station some distance away, and a passing shower over your house alone will not appear in it. Averages over two weeks are steady enough to act on. When the ratio is persistently above one, lower your assumed losses and keep the calibrated values for later estimates.

## Options

Most settings have sensible defaults that suit a fixed roof in a temperate climate. Ground reflectance matters for steeply tilted or wall mounted panels, and rises sharply with snow. The time step can be shortened from an hour to a few minutes when you care about the exact shape of a shadow moving across the roof, at a proportional cost in computing time. A tracking mount can be modelled by giving a function of sun position in place of a fixed tilt and azimuth.

Results include both totals and the hourly series behind them. Keeping the series makes it easy to overlay your household consumption and see how much of the generation you would use directly, how much would be exported, and what a battery of a given size might capture in between. The package does that accounting for energy only and leaves tariffs to you, since prices change more often than any library should.

## Accuracy and limits

With good measured irradiance, annual estimates typically land within several percent of the meter. With monthly climate averages the error for a particular year can be twice that or more, mostly because years differ from one another. Individual days can be far off. These figures are a guide for planning and should not be quoted as a guarantee to anyone paying for an installation.

The model does not handle bifacial panels, which collect light on their rear face, and it treats all panels in a plane as identical. It knows nothing about roof loading, wiring rules or permission from the grid operator. Gaklouxkos will tell you roughly what a given arrangement of glass and silicon can produce under a given sky. Whether that arrangement is safe to build is a question for a qualified installer standing on your roof.

## Testing your own assumptions

The most valuable habit when using an estimate like this is to vary one input at a time. Turn the azimuth of a plane by twenty degrees and see how little the annual total changes, then watch how much the hour of peak output moves. Raise the soiling loss to what you might see beside a dusty lane in August. Remove the tree from the horizon profile and compare December with and without it, which puts a number on a decision that otherwise tends to be argued about on feeling alone.

It also helps to write down the assumptions next to the result whenever you save one. An estimate without its inputs cannot be checked later, and six months on nobody remembers whether the shading survey had been done. The result object includes a plain description of every setting that went into it, including the defaults you never touched. Storing that description with the figure lets you rerun the calculation exactly, and lets a second person disagree with a specific line instead of with the total.

Finally, treat a single number with some suspicion, including one produced here. Running the same array over several different years of weather gives a range, and the width of that range is information a household can use. If the case for the panels holds at the dull end of the range, it is a comfortable decision. If it only holds in a bright year, that is worth knowing before anyone orders scaffolding.

## Sizing a battery

Once the hourly series exists, a common next question is whether storage would be worth having. Gaklouxkos can walk a simple battery through a year of generation and household demand, charging from surplus and discharging into shortfall. You give a usable capacity, a charge and discharge limit and a round trip efficiency. The answer is the energy that would have been bought anyway, the energy that would still be exported and the number of full cycles the battery would have completed.

Demand data matters more here than anything about the panels. A household that is out all day and cooks in the evening will use a battery very differently from one where someone works at home. If you have only a monthly bill, the library can spread it over a generic daily shape, but it labels the result as indicative. A few weeks of readings from a plug-in meter or a smart meter export will change the answer more than any refinement to the solar model.

It is worth running several capacities and plotting the gain from each step. The first few kilowatt hours of storage are filled and emptied on most days of the year, while a much larger unit sits partly idle through winter because there is rarely enough surplus to fill it. That flattening curve is usually visible by the third size you try. Gaklouxkos reports the figures and stops there, leaving the decision about price and payback to you, along with the question of backup during power cuts, which depends on wiring that no estimate can describe.

Electric vehicles can be treated in a similar way, as a large flexible load that is present only during certain hours. Describe when the car is usually at home and how much it needs on a typical day, and the simulation will tell you how much of that could come from the roof. For many commuters the honest answer is very little in winter and quite a lot on summer weekends.
